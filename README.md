# Desafio_Ransomware_Simulado
Desafio DIO Ransomware Simulado
1.	Introdução
Esse projeto tem carácter educacional, como objetivo explorar os assuntos abordados durante o decorrer do curso de Cyber Segurança, onde tivemos o módulo de malwares simulados, especificamente Ransomware, usando a linguagem de programação Python, na ide vscode. Com ambiente 100% controlado/virtual, essa simulação tem como objetivo proporcionar uma compreensão prática de todos os tópicos abordados durante o decorrer do curso.

2.	Descrição do Desafio
O desafio consistiu em implementar e documentar a simulação de malwares em um ambiente seguro, focando em:
•	Compreender o funcionamento prático de Ransomware e Keylogger;
•	Identificar como esses malwares exploram vulnerabilidades e brechas humanas;
•	Programar scripts simples em Python simulando ataques reais em ambiente controlado;
•	Refletir sobre estratégias de defesa e prevenção contra malwares;
•	Documentar seus experimentos e utilizar o GitHub como portfólio técnico.

3.	Estrutura do Projeto
O projeto está organizado da seguinte forma:
malware_simulado/
├── ransomware_simulado.py
├── keylogger_simulado.py
├── defesa_malware.md
├── README.md
└── /images (opcional, para capturas de tela)
Ransomware_simulado.py
Este script Python simula o comportamento de um ransomware. Ele gera uma chave de criptografia, cria arquivos de teste, criptografa-os e, em seguida, gera uma mensagem de resgate. Para fins educacionais, o script também inclui a funcionalidade de descriptografia.
Funcionalidades:
Geração e carregamento de chave de criptografia (filekey.key).
Criação de arquivos de teste (documento_secreto.txt, fotos_ferias.jpg, planilha_importante.xlsx).
Criptografia de arquivos usando cryptography.fernet.
Geração de LEIA_ME.txt com a mensagem de resgate.
Descriptografia dos arquivos (para demonstração).

keylogger_simulado.py
Este script Python simula um keylogger. Devido às restrições do ambiente de sandbox e para evitar a necessidade de permissões elevadas para captura de teclas reais, este script simula a captura de algumas sequências de texto e as registra em um arquivo de log. Ele também demonstra a tentativa de envio desses logs por e-mail.
Funcionalidades:
Simulação de captura de teclas e registro em simulated_keylog.txt.
Tentativa de envio do arquivo de log por e-mail usando smtplib.
Limpeza do arquivo de log após a tentativa de envio.
defesa_malware.md
Este documento detalha as medidas de prevenção e defesa contra Ransomware e Keyloggers, com base nos conhecimentos adquiridos e nos experimentos realizados. Aborda tópicos como backups, antivírus, atualizações, firewalls, conscientização do usuário, 2FA, gerenciadores de senhas e sandboxing.
Como Executar os Simuladores
Ransomware Simulado
Certifique-se de ter a biblioteca cryptography instalada:
pip3 install cryptography
Execute o script:
python3 ransomware_simulado.py
O script criará arquivos de teste, os criptografará, gerará a mensagem de resgate e, após sua interação, os descriptografará.
Keylogger Simulado
Este script não requer bibliotecas adicionais além das nativas do Python para a simulação atual.
Importante: Antes de executar, edite o arquivo keylogger_simulado.py e substitua "seu_email@example.com" e "sua_senha" pelas suas credenciais de e-mail para testar a funcionalidade de envio. Recomenda-se usar uma conta de e-mail secundária para testes.
Execute o script:
python3 keylogger_simulado.py
O script simulará a captura de teclas, registrará em simulated_keylog.txt e tentará enviar o arquivo por e-mail.
Reflexão sobre Defesa
Para uma análise aprofundada sobre as medidas de prevenção e defesa contra malwares, consulte o arquivo defesa_malware.md.

4.	Conclusão
Este laboratório prático permitiu aprofundar o conhecimento técnico sobre o comportamento de códigos maliciosos e evidenciou o papel crítico das camadas de segurança defensiva. Testar esses mecanismos em um ambiente isolado possibilitou compreender como as ameaças exploram vulnerabilidades, fornecendo base sólida para implementar contramedidas mais eficazes na proteção de infraestruturas e informações.
