## Olá, eu sou o Victor Hugo

Estudo Sistemas de Informação na UFU e trabalho com **cibersegurança e análise de dados**.
Gosto de construir ferramentas de defesa de ponta a ponta: coletar o dado, guardar bem
modelado num banco, escrever a regra que detecta o problema e mostrar o resultado de um
jeito que alguém consiga agir em cima.

Minha base vem do desenvolvimento em Java, e isso aparece nos projetos de segurança:
código testado, segredos fora do repositório e arquitetura com fronteiras bem definidas.

### Projetos em destaque

**[Radar Phishing](https://github.com/hugoamancio/radar-phishing)**, detector de golpes
contra clientes de banco. Monitora em tempo real os certificados emitidos na internet
(Certificate Transparency) atrás de domínios que imitam bancos, analisa e-mails (SPF, DKIM,
DMARC, links e linguagem), SMS e WhatsApp, valida boletos (FEBRABAN) e QR Codes Pix (BR Code)
e junta tudo num motor de risco de 0 a 100 que explica os motivos. Tem dashboard web,
alertas no Telegram e no Discord e relatório de inteligência com campanhas e IOCs em
STIX 2.1. Python, PostgreSQL e Docker, com 150 testes automáticos.

**[Honeypot Analytics](https://github.com/hugoamancio/honeypot-analytics)**, um mini-SIEM
sobre honeypot SSH. Os eventos de tentativa de invasão vão para um PostgreSQL modelado,
passam por 11 regras de detecção escritas em SQL e mapeadas ao MITRE ATT&CK e chegam a um
dashboard de triagem de alertas.

**[Sistema Mariposinha](https://github.com/hugoamancio/sistema-mariposinha)**, sistema de
gestão para uma loja de varejo de verdade: frente de caixa com leitor de código de barras,
estoque, devoluções, emissão fiscal, dashboard e trilha de auditoria. Roda offline, com
banco SQLite e arquitetura em camadas verificada por testes de ArchUnit.

**[Society Education](https://github.com/hugoamancio/projeto-integrador)**, Projeto
Integrador feito em grupo: gestão de ocorrências disciplinares escolares em Java/JSP com
banco MySQL modelado com procedures e triggers. Cuidei do front-end, da modelagem do banco
e da documentação. [Ver o sistema no ar](https://hugoamancio.github.io/projeto-integrador/)

### Tecnologias

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-336791?style=flat&logo=databricks&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white">
  <img alt="MITRE ATT&CK" src="https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat">
</p>
<p>
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white">
</p>

### O que eu uso no dia a dia

- **Segurança:** detecção de phishing, análise de e-mail (SPF, DKIM, DMARC), Certificate
  Transparency, honeypot, regras de detecção mapeadas ao MITRE ATT&CK, IOCs em STIX 2.1
- **Dados:** SQL, PostgreSQL, modelagem, migrações versionadas, dashboards
- **Programação:** Python, Java 21, JavaScript, testes automatizados
- **Ferramentas:** Docker, Git, GitHub Actions

<br>

<p align="center">
  <a href="https://www.linkedin.com/in/victor-hugo-amancio/">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white">
  </a>
  <a href="mailto:hugo.amancio2016@gmail.com">
    <img alt="E-mail" src="https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white">
  </a>
</p>
