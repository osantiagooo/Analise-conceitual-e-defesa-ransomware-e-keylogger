# Projeto de análise conceitual dos assuntos: Ransomware e Keylogger (Desafio DIO)

Projeto para documentação dos conceitos centrais do desafio proposto no bootcamp de cibersegurança da DIO.

> **Aviso:** Projeto com fins educacionais e defesa.

---

## 1. Análise das Ameaças 

### 1.1. Ransomware
* **Mecanismo:** Ameaça que restringe o acesso a arquivos por meio da criptografia, exigindo normalmente para a liberação, pagamento em criptomoedas (pela dificuldade de rastreabilidade e impossibilidade de estorno ou bloqueio da transação).

* **Criptografia e gestão de chaves:** Em cenários de teste controlado, a chave de recuperação é preservada em ambiente seguro. Já em incidentes reais, a perda ou o controle externo da chave torna a recuperação direta improvável.

* **Impacto:** Paralisa serviços críticos em empresas, resulta em perda de produtividade e pode vir acompanhada de dupla extorsão (vazamento prévio de dados).
Além disso, não há garantia que o resgate de fato será possível ou que os dados retornarão íntegros.

### 1.2. Keylogger
* **Funcionamento:** Classe de software voltada ao registro de eventos de entrada do usuário (como a digitação), com foco principal na captura de credenciais, sessões autenticadas e dados sensíveis.

* **Vetores de entrega:** Costuma ser implementado por engenharia social, anexos maliciosos ou instaladores adulterados.

* **Risco de exposição:** A captura contínua facilita movimentação lateral e fraudes financeiras mesmo sem alteração visível imediata nos arquivos do sistema.

---

## 2. Estratégia de Defesa

* **Contra o Ransomware:** O foco é impedir a execução do código malicioso, barrar sua propagação pela rede e garantir a recuperação sem o resgate.
- Manter três cópias dos dados em dois tipos de mídia diferente, sendo uma fora do local e outra offline.
- Dividir a rede em zonas isoladas e aplicar a política de privilégio mínimo.
- Manter sistemas operacionais, navegadores, e softwares sempre atualizados.

* **Contra o Keylogger:** Aqui a defesa foca em anular o valor das teclas pressionadas e detectar o espião.
- Exija um segundo fator de verificação, mesmo que um keylogger capture sua senha, o invasor não conseguirá acessar a conta sem o código temporário.
- Utilize cofres de senhas confiáveis que preenchem os campos de login diretamente.
- Teclados virtuais contornam a captura de teclas físicas, utilize para acessar bancos ou sistemas sensíveis.
- Utilize antimalwares e mantenha a varredura em tempo real e ativa e não instale softwares de fontes inseguras ou duvidosas.


* **Treinamento contra phishing. Como ambas as ameaças costumam chegar por e-mails falsos e anexos maliciosos, capacitar os usuários para identificar links suspeitos reduz drasticamente a taxa de infecção.**

