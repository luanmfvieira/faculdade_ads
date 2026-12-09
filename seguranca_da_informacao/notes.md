norma ISO/IEC 27001

ciclo PDCA

 Planejar (Plan) — antes de começar a implementar qualquer coisa, deve-se saber
exatamente de que precisa e o que quer atingir (objetivos);
 Fazer (Do) — uma vez que você sabe o que quer atingir, pode começar a imple-
mentar sua segurança da informação, continuidade de negócio, procedimentos
de qualidade ou o que quer que seja o foco da norma ISO abordada;
 Checar (Check) — para se ter certeza de que o planejamento foi realizado, é
necessário monitorar o sistema e medir se atingiu seus objetivos — esta é a fase
de verificação;
 Agir (Act) — finalmente, se e quando perceber que os objetivos não foram atingi-
dos, ou seja, não é aquilo que se planejou, é necessário cobrir a lacuna nesta fase.


Grandes empresas de tecnologia, bancos e telecomunicações formam a maioria das organizações certificadas na ISO/IEC 27001, pois lidam com grandes volumes de dados sensíveis e infraestrutura crítica.
A certificação costuma ser aplicada a produtos, serviços em nuvem ou unidades de negócio específicas dentro dessas corporações.

Big Techs e Nuvem (Global)

• Microsoft: Possui certificação para seus principais serviços em nuvem, como Azure, Microsoft 365 e Dynamics 365.
• Google: Certificada para o Google Cloud Platform (GCP), Google Workspace e diversas infraestruturas de data centers.
• Amazon (AWS): A Amazon Web Services mantém a certificação em toda a sua infraestrutura global de nuvem.
• IBM, Oracle e Salesforce: Todas mantêm certificações rigorosas para seus ambientes de software corporativo (SaaS) e bancos de dados.
• Zoom e Slack: Plataformas de comunicação que obtiveram o selo para garantir a confiança de clientes corporativos.

Grandes Empresas no Brasil

• Bancos e Fintechs: Instituições como Itaú Unibanco, Bradesco, Banco do Brasil, Nubank e Stone possuem certificações ISO 27001 em áreas críticas de tecnologia, processamento de pagamentos e meios eletrônicos.
• Tecnologia e Software: Gigantes brasileiras como TOTVS, Locaweb, Stefanini e CI&T utilizam a norma para atender grandes clientes e o setor público.
• Telecomunicações: Operadoras como Vivo (Telefônica), Claro e TIM mantêm a certificação especialmente para seus serviços corporativos (B2B) e data centers.
• Consultoria e Auditoria: As chamadas Big Four (PwC, Deloitte, EY e KPMG) são certificadas para proteger os dados confidenciais de seus clientes.


A sigla ISO/IEC 27001 representa a união das duas organizações internacionais que criaram a norma, seguida pelo código numérico que identifica a família de segurança da informação.
Cada parte do nome tem uma função específica:
• ISO (International Organization for Standardization): Organização Internacional de Normalização. É a entidade mundial que cria padrões para diversas indústrias. O termo "ISO" não é exatamente uma sigla em inglês, mas vem da palavra grega isos (que significa "igual"), escolhida para que a abreviação fosse a mesma em qualquer idioma.
• IEC (International Electrotechnical Commission): Comissão Eletrotécnica Internacional. É a organização parceira da ISO focada em padrões para tecnologias elétricas, eletrônicas e de computação. As duas atuam juntas por meio de um comitê conjunto (JTC 1) para criar normas de tecnologia da informação.
• 27000 (A Família): É o bloco numérico reservado exclusivamente para normas de Segurança da Informação. Outros exemplos conhecidos são a ISO 9000 (Qualidade) e a ISO 14000 (Meio Ambiente).
• 01 (O Número da Norma): Dentro da família 27000, o final 01 indica que esta é a norma principal e certificável, ou seja, aquela que define os requisitos obrigatórios para auditar e certificar uma empresa (enquanto a 27002, por exemplo, traz apenas diretrizes e boas práticas).
No Brasil, a norma também recebe o prefixo ABNT NBR (Associação Brasileira de Normas Técnicas – Norma Brasileira), ficando com o nome completo de ABNT NBR ISO/IEC 27001.

-------------------------------------------------------------------------------------------------------------------------

![alt text](image.png)

Um IDS de Rede (Network Intrusion Detection System, ou NIDS) é um sistema de segurança que monitora o tráfego de rede de forma automatizada para identificar atividades suspeitas ou tentativas de intrusão . Diferente de um firewall, que atua como uma barreira de bloqueio, o IDS de rede funciona como um "vigia" que analisa os pacotes que circulam pela rede para detectar comportamentos maliciosos, gerando alertas para os administradores .

![alt text](image-1.png)

Ethical Hacker

Kali
Para realizar esse trabalho de análise e testes de intrusão, diversas ferramentas
e muito conhecimento são necessários. Como forma de facilitar uma parte
dessa atividade, existe uma distribuição Linux própria em que os testadores
podem se basear como ponto de partida: Kali Linux.

Burp Suite é uma plataforma integrada para a realização de testes de segurança
em aplicações web. Suas diversas ferramentas funcionam perfeitamente em
conjunto para apoiar todo o processo de testes, de mapeamento e análise
de superfície de ataque de uma requisição inicial até encontrar e explorar
vulnerabilidades de segurança (PRTSWIGGER, 2018, documento on-line).

-------------------------------------------------------------------------------------------------------------------------

Tipos de Pentest — Resumo
Objetivo: cada tipo serve a um propósito específico, permitindo identificar diferentes problemas e falhas.

Tipo	Nível de conhecimento do testador
White Box	Conhecimento total do sistema/rede (IPs, configurações, auditoria etc.). O testador sabe exatamente como o alvo funciona.
Black Box	Nenhum conhecimento prévio do sistema/rede-alvo — o oposto do White Box.
Gray Box	Híbrido (mistura White + Black). O testador tem alguma informação relevante, mas não ampla/total (White) nem às cegas (Black).
Regra de ouro: White = tudo sabido · Black = nada sabido · Gray = parcialmente sabido.

-------------------------------------------------------------------------------------------------------------------------


Antivírus: software que detecta/remove malwares (vírus, worms) e protege PCs, tablets e smartphones. Vírus passam por 4 fases: dormente, propagação, ativação e ação.

Métodos de detecção: análise estática (definições/strings), análise dinâmica, heurística, checagem de integridade e quarentena.

Antivírus corporativo: proteção uniforme e global para todos os usuários; licença por número de usuários; execução descentralizada em segundo plano; inclui antispyware, firewall, controle de USB, gestão remota/nuvem.

Spam: e-mails indesejados, muitas vezes enviados por botnets/zumbis/spambots. Prejuízos: perda de mensagens importantes, conteúdo impróprio, perda de tempo, caixa lotada, classificação errada.

Antispam: black-lists/DNSBL, listas cinzas (rejeição temporária via SMTP), filtragem de conteúdo (palavras-chave e filtro bayesiano com aprendizado de máquina).

Premissas: usar antivírus de fabricante conhecido (evitar scareware), não instalar dois antivírus, manter atualizado, iniciar com o sistema e agendar varreduras completas.

-------------------------------------------------------------------------------------------------------------------------

Ferramenta para acompanhar tráfego de dados

Wireshark

Na internet existem sites para tipos de senha mais comuns, pode se usar desse método para evitar criar uma senha parecida com isso.

Tabela para consultas no wireshark

| Nível | Sigla | Significado | Para que serve |
|---|---|---|---|
| Muito comum | TCP | Transmission Control Protocol | Conexão confiável entre aplicações, com confirmação e reenvio |
| Muito comum | UDP | User Datagram Protocol | Transporte rápido, sem confirmação (vídeo, voz, jogos) |
| Muito comum | IP / IPv4 / IPv6 | Internet Protocol | Endereçamento e roteamento dos pacotes |
| Muito comum | DNS | Domain Name System | Traduz nomes de sites em endereços IP |
| Muito comum | TLS / TLSv1.2 / TLSv1.3 | Transport Layer Security | Criptografia do tráfego (HTTPS) |
| Muito comum | HTTP | Hypertext Transfer Protocol | Navegação web sem criptografia |
| Muito comum | QUIC | Quick UDP Internet Connections | Transporte moderno sobre UDP, usado por HTTP/3 |
| Muito comum | ARP | Address Resolution Protocol | Descobre o MAC a partir do IP na rede local |
| Muito comum | ICMP / ICMPv6 | Internet Control Message Protocol | Diagnóstico e erros (ping, traceroute) |
| Muito comum | DHCP | Dynamic Host Configuration Protocol | Distribui IP, gateway e DNS automaticamente |
| Comum | HTTP2 / HTTP3 | HTTP versão 2 e 3 | Web moderna, multiplexada e mais rápida |
| Comum | SSL | Secure Sockets Layer | Antecessor do TLS, hoje inseguro |
| Comum | NTP | Network Time Protocol | Sincroniza o relógio dos dispositivos |
| Comum | MDNS | Multicast DNS | Descoberta de nomes e serviços na rede local |
| Comum | LLMNR | Link-Local Multicast Name Resolution | Resolução de nomes local no Windows |
| Comum | SSDP | Simple Service Discovery Protocol | Descoberta de dispositivos UPnP (TVs, impressoras) |
| Comum | IGMP | Internet Group Management Protocol | Gerencia grupos multicast |
| Comum | STP | Spanning Tree Protocol | Evita loops em switches |
| Comum | LLDP / CDP | Link Layer Discovery / Cisco Discovery Protocol | Switches e equipamentos anunciam informações aos vizinhos |
| Comum | SSH | Secure Shell | Acesso remoto seguro a terminais |
| Comum | SMB / SMB2 | Server Message Block | Compartilhamento de arquivos e impressoras no Windows |
| Comum | NBNS | NetBIOS Name Service | Resolução de nomes NetBIOS no Windows antigo |
| Comum | 802.11 | Wi-Fi (IEEE 802.11) | Quadros da rede sem fio |
| Intermediário | FTP / FTP-DATA | File Transfer Protocol | Transferência de arquivos, sem criptografia |
| Intermediário | SMTP | Simple Mail Transfer Protocol | Envio de e-mail |
| Intermediário | POP3 / IMAP | Post Office Protocol / Internet Message Access Protocol | Recebimento de e-mail |
| Intermediário | Telnet | Telnet | Acesso remoto sem criptografia |
| Intermediário | RDP | Remote Desktop Protocol | Área de trabalho remota do Windows |
| Intermediário | SNMP | Simple Network Management Protocol | Monitoramento de equipamentos de rede |
| Intermediário | Syslog | System Logging | Envio de logs para servidor central |
| Intermediário | LDAP | Lightweight Directory Access Protocol | Consulta a diretórios (Active Directory) |
| Intermediário | Kerberos | Kerberos | Autenticação em domínios Windows |
| Intermediário | RTP / RTCP | Real-time Transport (Control) Protocol | Áudio e vídeo em tempo real |
| Intermediário | SIP | Session Initiation Protocol | Sinalização de chamadas VoIP |
| Intermediário | DTLS | Datagram TLS | TLS sobre UDP (WebRTC, VPN) |
| Intermediário | TFTP | Trivial File Transfer Protocol | Transferência simples de arquivos (boot, firmware) |
| Intermediário | VRRP / HSRP | Virtual / Hot Standby Router Protocol | Redundância de gateway |
| Intermediário | OSPF / BGP / RIP | Protocolos de roteamento | Roteadores trocam rotas entre si |
| Intermediário | PPP / PPPoE | Point-to-Point Protocol (over Ethernet) | Conexão discada ou de provedor |
| Intermediário | VLAN (802.1Q) | Virtual LAN | Separa redes logicamente no switch |
| Intermediário | GRE / IPsec / ESP / ISAKMP | Túneis e VPN | Tunelamento e criptografia entre redes |
| Raro | RADIUS / TACACS+ | Autenticação centralizada | Controle de acesso a Wi-Fi e equipamentos |
| Raro | Modbus / DNP3 / S7comm | Protocolos industriais | Comunicação com CLPs e automação |
| Raro | MQTT / CoAP | Protocolos de IoT | Mensagens leves para sensores |
| Raro | RTSP | Real Time Streaming Protocol | Controle de streaming (câmeras IP) |
| Raro | NFS | Network File System | Compartilhamento de arquivos no Linux |
| Raro | iSCSI | Internet SCSI | Armazenamento em bloco pela rede |
| Raro | SCTP | Stream Control Transmission Protocol | Transporte usado em telecom |
| Raro | VXLAN / MPLS | Encapsulamento e rotulagem | Redes de datacenter e operadoras |
| Raro | Bluetooth / USB | Captura de outras interfaces | Tráfego de dispositivos locais |
| Raro | TDS / MySQL / PGSQL | Protocolos de banco de dados | Consultas a SQL Server, MySQL e PostgreSQL |

-----------------------------------------------------------------------------------------------------------------------

Sniffing (Sniffing de Rede)
É a prática de monitorar e capturar todos os pacotes de dados que passam por uma rede, usando um software ou dispositivo. Pense nisso como "escutar" o tráfego da rede. Embora possa ser usado legitimamente para diagnosticar problemas, em mãos maliciosas serve para roubar informações sensíveis, como senhas e dados financeiros, que trafegam sem criptografia .

Cross-Site Scripting (XSS)
É um tipo de ataque de injeção onde um invasor consegue inserir um script malicioso (geralmente JavaScript) em uma página web confiável. Quando outra pessoa visita essa página, o script é executado no navegador da vítima sem que ela saiba. Isso permite que o atacante roube cookies de sessão, redirecione a vítima para sites falsos ou realize ações em nome dela .


Métodos de segurança ao criar um site (No caso do uso de frameworks confirmar se já vem com tudo, se não houver, inserir manualmente    )
1. Nunca confie no que o usuário digita. Valide e escape tudo antes de mostrar na página, para o código não ser executado.
2. Cookies de sessão com HttpOnly e Secure, para script não ler e para só trafegarem por HTTPS.
3. Use HTTPS no site inteiro, para evitar o sniffing.
4. Use consultas parametrizadas no banco de dados, para evitar SQL injection.
5. Configure o Content Security Policy, que limita de onde os scripts podem rodar.
6. Mantenha tudo atualizado e, se puder, coloque um WAF na frente.

-----------------------------------------------------------------------------------------------------------------------
Certificados digitais e sessões

Certificados de servidor usam chave pública e assinatura de uma Autoridade de Certificação (CA) para comprovar a identidade de um site (HTTPS). Quando um certificado é revogado, seu número serial entra na lista de revogação da CA.

Sessões guardam informações do visitante entre páginas (ex.: carrinho, login). São dados sensíveis, e o roubo de sessão (session hijacking) permite ao invasor agir como o usuário.

Cookies armazenam dados no cliente e retornam ao servidor, mas trafegam sem criptografia no HTTP — por isso o flag de segurança exige HTTPS.

Ataques a clientes

Sequestro de sessão: invasor intercepta e assume uma sessão legítima (por forçar, roubar ou calcular o ID).

Phishing: e-mail ou site falso para obter dados confidenciais (ex.: cartão).

Clickjacking: clique do usuário é desviado para uma ação não pretendida.

XSS: injeção de código no site, executado no navegador da vítima — persistente (fica no site) ou não persistente.

CSRF: site malicioso faz o usuário executar comandos em outro site de confiança (oposto ao XSS).

Ataques a servidores

Scripts de servidor: código roda no servidor (ex.: PHP); cliente só vê o HTML resultante.

Inclusão de script vulnerável: RFI (arquivo remoto) e LFI (arquivo local, no próprio servidor da vítima).

Injeção SQL: invasor rompe a interação controlada com o banco de dados para acessá-lo diretamente.

Vulnerabilidades em protocolos TCP/IP

Distribuídos em 5 camadas (aplicação, transporte, rede, enlace, física).

Exemplos por camada: aplicação (HTTP: caching, sequestro de sessão, envenenamento de cookies; DNS: spoofing, envenenamento de cache); transporte (escaneamento de portas, SYN flooding, TCP LAND); rede (força bruta, spoofing, HTTP flooding, clickjacking, DoS, Smurf/Fraggle).

Defesas: criptografia, isolamento físico, filtragem de pacotes, autenticação e firewalls (ex.: IPSec na camada IP, PGP em e-mail).

-----------------------------------------------------------------------------------------------------------------------

    Rootkit: é um malware que altera utilitários do sistema em uso ou do
sistema operacional. Muitas vezes, esconde arquivos do disco. Rootkits
são, frequentemente, utilizados para esconder ações maliciosas ou outros
tipos de malware, como Cavalos de Troia

Site virus total para verificar links ou arquivos (Não mandar com dados pessoais)

    










