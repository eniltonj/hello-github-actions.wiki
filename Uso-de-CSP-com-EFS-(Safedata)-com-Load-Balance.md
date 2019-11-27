A CSP lê suas configurações de um arquivo ini no perfil do usuário que roda a aplicação. A libclient lê suas configurações de variáveis de ambiente (quando a mesma variável é definida para o usuário e para o sistema, prevalece o valor setado para o usuário). O nosso configurador sempre grava o ini e as env vars no escopo do usuário, o que dispensa necessidade de elevação de privilégio no UAC e elimina todo tipo de problema relacionado com permissões.

No produto Safedata, parte da suite Safe365 a criptografia de arquivos e pastas no Windows é feita via tecnologia EFS.

Para o EFS a CSP e a libclient são DLLs carregadas pelo subsistema `LSASS`. No entanto o descritor de segurança atribuído a cada uma delas é diferente:

- para a lib o usuário corrente é a conta de sistema (SYSTEM)
- para a CSP o usuário corrente é aquele autenticado pelo windows.
obs: isto foi observado empiricamente num Win 8.1, não encontrei formalização da MS.

Para nós o efeito prático é que as configurações da CSP ficam no arquivo do perfil do usuário e as configurações da lib ficam nas env vars de sistema. Portanto qualquer configuração para a lib no contexto de EFS será sempre system wide.

As nossas env vars são:
```batch
DFENCE_BALANCE_SUSPEND_TIME
DFENCE_DISABLE_SESSION_CACHE
DFENCE_LOAD_BALANCE_LIST
DFENCE_LOG_FLUSH
DFENCE_LOG_LEVEL
DFENCE_LOG_PATH
DFENCE_MAX_CONNECT_RETRIES
DFENCE_MAX_SOCKET_RETRIES
DFENCE_MAX_SSL_CONNECT_RETRIES
```
Entre elas está a configuração de Balanceamento de carga (`DFENCE_LOAD_BALANCE_LIST`).

Quando o usuário tem apenas um HSM e indica o IP na conf da CSP, este será o IP usado. Se as env vars não estiverem definidas no escopo de sistema a lib usará valores default (o manual descreve o comportamento em caso de env vars não definidas).

Quando o usuário seleciona o LB no configurador da lib está setando a env var no escopo dele, não do sistema, o EFS/LSASS não vê esta configuração e vai continuar usando o IP da configuração da CSP.

A solução é criar manualmente a env var `DFENCE_LOAD_BALANCE_LIST` no escopo de sistema, e deixar o arquivo apontado com a lista de IPs em local acessível à conta de sistema. Se o usuário não for um admin vai precisar de elevação para esta tarefa.

Note que vale o mesmo para todas as env vars da lib, inclusive as de log e cache.

#### Testes de Validação 

Ambiente de teste para validação:

Montamos ambiente com:

```config
Win 8.1 10.0.1.94, user Orea (não admin)
HSM1 : 10.0.62.16
HSM2: 10.0.62.17
```

O ini da CSP:
```ini
[general]
usr=enilton
pwd=97C78A5A2EBB0C16
host=192.168.1.1
port=4433
timeout=0
debug=2
retpd=300
log_path=C:\Users\orea\AppData\Local\DinamoNetworks\log\DN_HsmCsp.log
show_dlg=0
enc_section=1
spb_mode=0
keep_alive=0
sess_timeout=240
auto_reconnect=1
thread_safe=0
[containers]
default_container=;
cont_efs=orea_k;orea_k
```
Env vars do usuário Orea:

```batch
DFENCE_BALANCE_SUSPEND_TIME=120
DFENCE_DISABLE_SESSION_CACHE=0
DFENCE_LOAD_BALANCE_LIST_DISABLED=C:\Users\orea\AppData\Roaming\DinamoNetworks\dinamo_hsm_lbalance.ini
DFENCE_LOG_FLUSH=1
DFENCE_LOG_LEVEL=3
DFENCE_LOG_PATH=C:\Users\orea\AppData\Local\DinamoNetworks\log\tacndlib.log
DFENCE_MAX_CONNECT_RETRIES=0
DFENCE_MAX_SOCKET_RETRIES=0
DFENCE_MAX_SSL_CONNECT_RETRIES=0
```
Env vars do sistema:
```
DFENCE_BALANCE_SUSPEND_TIME=17
DFENCE_DISABLE_SESSION_CACHE=0
DFENCE_LOAD_BALANCE_LIST=C:\Windows\System32\config\systemprofile\AppData\Roaming\DinamoNetworks\dinamo_hsm_lbalance.ini
DFENCE_LOG_FLUSH=1
DFENCE_LOG_LEVEL=3
DFENCE_LOG_PATH=c:\mytemp\log\lib-by-system.log
DFENCE_MAX_CONNECT_RETRIES=1
DFENCE_MAX_SOCKET_RETRIES=1
DFENCE_MAX_SSL_CONNECT_RETRIES=1
```
Arquivo `C:\Windows\System32\config\systemprofile\AppData\Roaming\DinamoNetworks\dinamo_hsm_lbalance.ini` :
```config
10.0.62.16 4433
10.0.62.17 4433
```
Note que o LB está habilitado no sistema, desabilitado no usuário e o IP do HSM na conf da CSP é inválido. O EFS só poderá funcionar se o LSASS carregar a info de LB das env vars de sistema.

O acesso ao arquivo protegido por EFS funciona corretamente nesta configuração.

Pela análise dos logs da CSP e da lib é possível verificar que se trata do mesmo processo (lsass.exe, pid 576). A CSP loga o IP inválido na abertura de sessão, mas ele é ignorado pela lib, que usa os IPs do LB.

Parte de log da CSP (em `C:\Users\orea\AppData\Local\DinamoNetworks\log`):
```
[10/07/2015 11:35:46] [0588] I caller: 'C:\Windows\system32\lsass.exe' pid: [576]
[10/07/2015 11:35:46] [0588] I [CConfigBag::Log] CSP Parameters:
[10/07/2015 11:35:46] [0588] I [CConfigBag::Log] Timeout                 :0
[10/07/2015 11:35:46] [0588] I [CConfigBag::Log] Show password dialog    :No
[10/07/2015 11:35:46] [0588] I [CConfigBag::Log] Log level               :2
[10/07/2015 11:35:46] [0588] I [CConfigBag::Log] Encrypted session       :Yes
[10/07/2015 11:35:46] [0588] I [CConfigBag::Log] SPB Mode                :No
[10/07/2015 11:35:46] [0588] I [CConfigBag::Log] Auto Reconnect          :Yes
[10/07/2015 11:35:46] [0588] I [CConfigBag::Log] Thread Lock             :No
[10/07/2015 11:35:46] [0588] I [log_hsm_params] Master Params - Addr: '192.168.1.1', Port: 4433, User: 'enilton', Pwd: ''
[10/07/2015 11:35:48] [0588] D [CPAcquireContext] Container:'(null)' Flags:4026531904  CSP Version:2.0.0.2
[10/07/2015 11:35:48] [0588] D [CPAcquireContext] Flags: CRYPT_NEWKEYSET:0 CRYPT_DELETEKEYSET:0 CRYPT_VERIFYCONTEXT:1 CRYPT_MACHINE_KEYSET:0 CRYPT_SILENT:1
[10/07/2015 11:35:48] [0588] D [CHsm::CHsm] Keep Alive thread disabled.
[10/07/2015 11:35:48] [0588] D [CHsm::Connect] attempt on hsm...
[10/07/2015 11:35:48] [0588] D [CHsm::connect] DOpenSession() Host: 192.168.1.1, User: enilton, Port: 4433, ret: 0
[10/07/2015 11:35:48] [0588] D [hsm_connect] connected on hsm
[10/07/2015 11:35:48] [0588] D [CPAcquireContext] Return: TRUE. hProv = 0x0000000053030EC0
[10/07/2015 11:35:48] [0588] D [CPGetProvParam] hProv: 0x0000000053030EC0
[10/07/2015 11:35:48] [0588] D [CPGetProvParam] dwFlags:0
[10/07/2015 11:35:48] [0588] D [CPGetProvParam] pcbDataLen: 0x0000000051E9FA38
[10/07/2015 11:35:48] [0588] D [CPGetProvParam] dwParam:3  pbData:0x0000000051E9FA30 BUFFER_LEN:4
[10/07/2015 11:35:48] [0588] D [CPGetProvParam] Return: True. Success!
[10/07/2015 11:35:48] [0588] D [CPReleaseContext] hProv: 0x0000000053030EC0
[10/07/2015 11:35:48] [0588] D [CPReleaseContext] dwFlags:0
[10/07/2015 11:35:48] [0588] D [CHsm::Disconnect] return: SUCCESS
[10/07/2015 11:35:48] [0588] D [CPReleaseContext] CSP context was released
[10/07/2015 11:35:48] [0588] D [CPReleaseContext] Return: TRUE.Success!
[10/07/2015 11:36:56] [0560] D [CPAcquireContext] Container:'cont_efs' Flags:64  CSP Version:2.0.0.2
[10/07/2015 11:36:56] [0560] D [CPAcquireContext] Flags: CRYPT_NEWKEYSET:0 CRYPT_DELETEKEYSET:0 CRYPT_VERIFYCONTEXT:0 CRYPT_MACHINE_KEYSET:0 CRYPT_SILENT:1
[10/07/2015 11:36:56] [0560] D [CHsm::CHsm] Keep Alive thread disabled.
[10/07/2015 11:36:56] [0560] D [CHsm::Connect] attempt on hsm...
[10/07/2015 11:36:56] [0560] D [CHsm::connect] DOpenSession() Host: 192.168.1.1, User: enilton, Port: 4433, ret: 0
[10/07/2015 11:36:56] [0560] D [hsm_connect] connected on hsm
[10/07/2015 11:36:56] [0560] D [CPAcquireContext] Return: TRUE. hProv = 0x0000000053036D10
 ``` 
Parte de log da lib (em C:\mytemp\log):
 ```
[2015/07/10 11:35:47] [588] I [LogCaller]                               Caller:'C:\Windows\system32\lsass.exe' PID:[576]
[2015/07/10 11:35:47] [588] I [Log]                                     Initializing library. Version [1.3.2.15].
[2015/07/10 11:35:47] [588] I [Log]                                     Log file: 'c:\mytemp\log\lib-by-system.log' level: 3 flush: 1
[2015/07/10 11:35:47] [588] D [DInitialize]                                dwReserved:[0]
[2015/07/10 11:35:47] [588] D [DInitialize]                                Connect retries:[1]             'DFENCE_MAX_CONNECT_RETRIES'
[2015/07/10 11:35:47] [588] D [DInitialize]                                SSL Connect retries:[1]         'DFENCE_MAX_SSL_CONNECT_RETRIES'
[2015/07/10 11:35:47] [588] D [DInitialize]                                Socket retries:[1]              'DFENCE_MAX_SOCKET_RETRIES'
[2015/07/10 11:35:47] [588] D [DInitialize]                                Send timeout:[0]                'DFENCE_SEND_TIMEOUT'
[2015/07/10 11:35:47] [588] D [DInitialize]                                Receive timeout:[0]             'DFENCE_RECV_TIMEOUT'
[2015/07/10 11:35:47] [588] D [DInitialize]                                Naggle Enabled:[0]              'DFENCE_ENABLE_NAGGLE'
[2015/07/10 11:35:47] [588] D [DInitialize]                                Load balance suspend time:[17]   'DFENCE_BALANCE_SUSPEND_TIME'
[2015/07/10 11:35:47] [588] D [DInitialize]                                Load balance list file:'C:\Windows\System32\config\systemprofile\AppData\Roaming\DinamoNetworks\dinamo_hsm_lbalance.ini' 'DFENCE_LOAD_BALANCE_LIST'
[2015/07/10 11:35:47] [588] D [DInitialize]                                Log path:'c:\mytemp\log\lib-by-system.log' 'DFENCE_LOG_PATH'
[2015/07/10 11:35:47] [588] D [DInitialize]                                Log level:[3]                   'DFENCE_LOG_LEVEL'
[2015/07/10 11:35:47] [588] D [DInitialize]                                Log flush:[1]                   'DFENCE_LOG_FLUSH'
[2015/07/10 11:35:47] [588] D [StartLoadBalancingSystem]                   Load Balance list [0]: 'C:\Windows\System32\config\systemprofile\AppData\Roaming\DinamoNetworks\dinamo_hsm_lbalance.ini'.
[2015/07/10 11:35:47] [588] I [Log]                                     Initializing library. Version [1.3.2.15].
[2015/07/10 11:35:47] [588] I [Log]                                     Log file: 'c:\mytemp\log\lib-by-system.log' level: 3 flush: 1
[2015/07/10 11:35:47] [588] D [StartLoadBalancingSystem]                   Server:'10.0.62.16' Port:4433 Index:0
[2015/07/10 11:35:47] [588] D [StartLoadBalancingSystem]                   Server:'10.0.62.17' Port:4433 Index:1
[2015/07/10 11:35:48] [588] I [DInitialize]                                SSL initialized
[2015/07/10 11:35:48] [588] I [DInitialize]                                Session chache: ENABLED
[2015/07/10 11:35:48] [588] D [DInitialize]                             Return: 0
[2015/07/10 11:35:48] [588] D [DOpenSession]                            *phSession:0000000000000000  dwParam:16  dwDataLen:180  dwFlags:1
[2015/07/10 11:35:48] [588] D [DOpenSession]                               Flags: LB_BYPASS:0 CLEAR_CONN: 0 USER_INTERACTIVE:0 ENCRYPTED_CONN:1 CACHE_BYPASS:0
[2015/07/10 11:35:48] [588] D [DOpenSession]                               Free Session Cache - dwParam:16 dwFlags:1
[2015/07/10 11:35:48] [588] I [InitializeConnection]                    HSM: 10.0.62.16 Port: 4433 Session: encrypted
[2015/07/10 11:35:48] [588] D [InitializeConnection]                       Connected: yes [Try: 0] [Ret: 0]
[2015/07/10 11:35:48] [588] D [InitializeConnection]                       Initiating server handshake
[2015/07/10 11:35:48] [588] D [InitializeConnection]                       Encrypted session
[2015/07/10 11:35:48] [588] D [InitializeConnection]                       TLS Hand shake response:0  Retry:0
[2015/07/10 11:35:48] [588] D [InitializeConnection]                       Authentication type: User, Password and OTP
[2015/07/10 11:35:48] [588] D [AuthenticationPwd]                       User: enilton
[2015/07/10 11:35:48] [588] D [CacheSession]                               Load balance active
[2015/07/10 11:35:48] [588] D [DOpenSession]                            Return: 0  Session: 000000CB52ED50C0 ServerList: 0 Server: 0 Socket: 3892
[2015/07/10 11:35:48] [588] D [DCloseSession]                           Session: 000000CB52ED50C0  Flags: 0 Socket: 3892
[2015/07/10 11:35:48] [588] D [CacheSession]                               [LIBERAR_SESSAO] [0] [0]
[2015/07/10 11:35:48] [588] I [FinalizeConnection]                      Connection kept (stored in the connection cache) [3892]
[2015/07/10 11:35:48] [588] D [DCloseSession]                           return:0
 ```