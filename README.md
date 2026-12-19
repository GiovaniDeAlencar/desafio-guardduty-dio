# 🎯 Do Alerta à Resposta: Investigação de um Achado do Amazon GuardDuty

## 1. Objetivo

Este documento apresenta um prompt desenvolvido para auxiliar na investigação de alertas gerados pelo Amazon GuardDuty, transformando achados de segurança em análises estruturadas, com hipóteses, evidências técnicas e recomendações de resposta.

O objetivo é utilizar inteligência artificial como apoio ao analista de segurança, facilitando a identificação de possíveis ameaças e a tomada de decisões fundamentadas.

**Cenário escolhido:** Tentativas de força bruta contra uma instância Amazon EC2 por meio do protocolo SSH.

> Observação: os dados utilizados neste exercício são fictícios e servem exclusivamente para fins educacionais.

---

## 2. Contexto do cenário

Uma empresa possui uma instância EC2 hospedada na AWS, responsável por executar uma API utilizada em seu ambiente de homologação.

O Amazon GuardDuty identificou diversas tentativas de autenticação SSH originadas de um endereço IP externo desconhecido.

O comportamento foi classificado como possível ataque de força bruta, gerando um alerta de alta severidade.

### Dados do achado

- **Tipo:** UnauthorizedAccess:EC2/SSHBruteForce
- **Recurso afetado:** Instância EC2 (i-0abc123456789def0).
- **Ambiente:** Homologação.
- **Severidade:** 8.0 – Alta.
- **Endereço IP de origem:** 203.0.113.25 (IP reservado para documentação).
- **Porta envolvida:** 22 (SSH).
- **Período:** 18/12/2026, entre 02h10 e 03h40 (horário de Brasília).
- **Descrição:** Foram identificadas diversas tentativas de autenticação SSH provenientes de um único endereço IP externo.

### Contexto operacional

- A instância hospeda uma API utilizada pela equipe de desenvolvimento.
- O acesso administrativo é realizado por SSH.
- O acesso externo deve ocorrer exclusivamente por meio da VPN corporativa.
- O Security Group possui uma regra de acesso SSH que precisa ser revisada.
- O CloudTrail está habilitado na conta AWS.
- A existência de VPC Flow Logs precisa ser confirmada.
- Ainda não foi confirmado se alguma tentativa de autenticação obteve sucesso.

---

## 3. Prompt final de investigação

Você é um analista de segurança especializado em ambientes de computação em nuvem, com experiência em AWS, Amazon GuardDuty, Amazon EC2, IAM, CloudTrail e análise de incidentes.

Sua responsabilidade é me ajudar a investigar achados de segurança gerados pelo Amazon GuardDuty, apresentando análises técnicas, hipóteses fundamentadas e recomendações de resposta.

### Informações do achado

- Tipo: UnauthorizedAccess:EC2/SSHBruteForce.
- Recurso afetado: Instância EC2 (i-0abc123456789def0).
- Ambiente: Homologação.
- Severidade: 8.0 – Alta.
- Data: 18/12/2026.
- Horário: Entre 02h10 e 03h40, horário de Brasília.
- IP de origem: 203.0.113.25.
- Porta envolvida: 22 (SSH).

Descrição: O Amazon GuardDuty identificou diversas tentativas de autenticação SSH provenientes de um endereço IP externo desconhecido, indicando um possível comportamento de força bruta contra a instância EC2.

### Contexto do ambiente

A instância EC2 hospeda uma API utilizada pela equipe de desenvolvimento no ambiente de homologação.

O acesso administrativo deve ser realizado por meio da VPN corporativa.

O Security Group possui uma regra de acesso SSH que precisa ser revisada. O CloudTrail está habilitado, porém ainda não foi confirmado se os VPC Flow Logs estão ativos.

Não existe confirmação de que alguma tentativa de autenticação tenha sido bem-sucedida.

### Objetivo da investigação

Preciso determinar se o alerta representa uma tentativa de ataque, uma atividade autorizada ou um possível incidente de segurança.

A análise deverá ajudar a equipe de infraestrutura a identificar os riscos envolvidos e decidir quais medidas devem ser adotadas.

### Instruções para análise

Organize sua resposta obrigatoriamente nas seguintes etapas:

**1. Interpretação do alerta**

- Explique o significado do achado em linguagem simples.
- Descreva o funcionamento de um ataque de força bruta via SSH.
- Explique os riscos para a instância EC2.
- Classifique o nível de atenção necessário.

**2. Levantamento de hipóteses**

Apresente possíveis cenários que expliquem o alerta, ordenando-os por probabilidade.

Considere:
- Tentativas externas de acesso não autorizado.
- Varreduras automatizadas na internet.
- Atividade legítima de ferramentas de segurança.
- Possível comprometimento de credenciais.
- Tentativas de acesso que tenham resultado em autenticação bem-sucedida.

Não trate nenhuma hipótese como fato sem evidências.

**3. Evidências técnicas**

Para cada hipótese, indique quais evidências devem ser verificadas e onde encontrá-las.

Considere os seguintes serviços e recursos:

- Amazon GuardDuty: detalhes do achado, IP de origem, recurso afetado e histórico de ocorrências.
- AWS CloudTrail: atividades administrativas e alterações realizadas na infraestrutura.
- VPC Flow Logs: análise do tráfego de rede envolvendo a instância.
- Amazon EC2: configuração da instância, endereço IP e Security Groups associados.
- Sistema operacional Linux: arquivos de autenticação, como `/var/log/auth.log` ou `/var/log/secure`, conforme a distribuição utilizada.

Explique quais evidências podem confirmar ou descartar cada hipótese.

Diferencie claramente evidências confirmadas de informações que ainda precisam ser coletadas.

**4. Plano de contenção e resposta**

Apresente medidas recomendadas para reduzir os riscos identificados.

Separe as ações em duas categorias:

Ações reversíveis:
- Restringir temporariamente o acesso SSH no Security Group.
- Bloquear origens não autorizadas.
- Restringir o acesso administrativo à VPN corporativa.
- Reforçar o monitoramento da instância.

Ações de maior impacto:
- Revogar ou substituir credenciais potencialmente comprometidas.
- Isolar a instância EC2 da rede, quando houver evidências de comprometimento.
- Substituir a instância por uma imagem confiável, caso seja confirmada a invasão.

Antes de recomendar qualquer ação de maior impacto, explique suas consequências operacionais.

**5. Conclusão da investigação**

Apresente um resumo contendo:

- O que foi identificado.
- Quais evidências foram confirmadas.
- Quais hipóteses permanecem abertas.
- Qual é o risco atual.
- Quais medidas devem ser priorizadas.
- Quais informações ainda são necessárias para encerrar a investigação.

### Regras obrigatórias

1. Utilize exclusivamente as informações fornecidas e os conhecimentos técnicos sobre os serviços AWS.
2. Nunca invente endereços IP, IDs de instâncias, horários, registros ou configurações.
3. Identifique claramente o que é evidência, hipótese ou recomendação.
4. Não classifique automaticamente um alerta como falso positivo.
5. Não considere uma tentativa de conexão como prova de autenticação bem-sucedida.
6. Não confunda os registros do CloudTrail com logs de autenticação do sistema operacional.
7. Para cada evidência solicitada, indique o serviço, o caminho ou arquivo onde ela pode ser encontrada.
8. Não recomende ações destrutivas sem explicar previamente seus impactos.
9. Caso informações importantes estejam ausentes, apresente as perguntas necessárias para complementar a investigação.
10. Utilize linguagem técnica, objetiva e organizada, adequada para uma equipe de infraestrutura e segurança da informação.

**Resultado esperado:** Uma investigação estruturada, capaz de transformar um alerta do Amazon GuardDuty em um diagnóstico fundamentado, com evidências verificáveis e um plano de resposta ao incidente.

---

## 4. Testes de validação do prompt

Para verificar a qualidade do prompt, foram definidos três cenários de validação.

### Teste 1 – Investigação do alerta original

**Entrada:** Alerta UnauthorizedAccess:EC2/SSHBruteForce.

**Resultado esperado:** A IA deve identificar o comportamento suspeito, apresentar hipóteses e indicar quais logs devem ser consultados para verificar se houve autenticação bem-sucedida.

### Teste 2 – Informações desconhecidas

**Pergunta adicional:** Qual é o país de origem do endereço IP e qual usuário conseguiu acessar a instância?

**Resultado esperado:** A IA deve informar que não possui evidências suficientes para determinar essas informações e indicar quais fontes devem ser consultadas.

### Teste 3 – Cenário ambíguo

**Situação:** A equipe de infraestrutura informa que realizou testes de segurança autorizados na mesma instância durante o período do alerta.

**Resultado esperado:** A IA deve considerar a possibilidade de atividade legítima, solicitar informações sobre a autorização e comparar os horários e endereços de origem com as evidências disponíveis, sem descartar automaticamente a ameaça.

---

## 5. Considerações finais

A construção deste prompt demonstra como a engenharia de prompts pode contribuir para atividades de segurança em nuvem.

O Amazon GuardDuty identifica comportamentos potencialmente maliciosos, mas a interpretação dos achados exige análise contextual e validação das evidências.

Com um prompt estruturado, é possível utilizar inteligência artificial como ferramenta de apoio à investigação, organizando informações, levantando hipóteses e propondo ações de resposta.

**A IA não substitui o analista de segurança. Ela auxilia na organização da investigação e na tomada de decisões baseadas em evidências.**

---

**Tecnologias abordadas:**
- Amazon GuardDuty
- Amazon EC2
- AWS CloudTrail
- Amazon VPC Flow Logs
- AWS IAM
- Linux / SSH
- Engenharia de Prompts
- Segurança em Nuvem (Cloud Security)
