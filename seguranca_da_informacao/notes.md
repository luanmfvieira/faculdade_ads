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


