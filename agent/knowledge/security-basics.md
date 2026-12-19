
# Fundamentos de Segurança da Informação

Este documento reúne conceitos básicos de segurança da informação para auxiliar na identificação e análise de vulnerabilidades.

## 1. Vulnerabilidade

Uma vulnerabilidade é uma falha em um sistema, aplicação, configuração ou processo que pode ser explorada e comprometer a segurança.

Exemplos:
- SQL Injection.
- Senhas fracas.
- Falhas de autenticação.
- Sistemas desatualizados.
- Configurações incorretas de permissões.

## 2. Ameaça

Uma ameaça é qualquer situação, ação ou agente que possa explorar uma vulnerabilidade e causar danos a um sistema ou aos seus dados.

Exemplos:
- Ataques de força bruta.
- Malware.
- Phishing.
- Acesso não autorizado.
- Exploração de falhas em aplicações.

## 3. Risco

O risco representa a possibilidade de uma ameaça explorar uma vulnerabilidade e causar algum impacto.

Para avaliar um risco, devem ser considerados:
- Probabilidade: chance de a ameaça ocorrer.
- Impacto: consequência caso a vulnerabilidade seja explorada.
- Severidade: classificação geral do risco considerando a probabilidade e o impacto.

## 4. Tríade CIA

A segurança da informação é baseada em três princípios fundamentais:

### Confidencialidade
Garante que as informações sejam acessadas somente por pessoas autorizadas.

### Integridade
Garante que os dados permaneçam corretos e não sejam modificados sem autorização.

### Disponibilidade
Garante que sistemas e informações estejam disponíveis quando necessário.

## 5. Boas práticas de segurança

- Utilizar senhas fortes e autenticação multifator.
- Manter sistemas e aplicações atualizados.
- Validar e tratar corretamente os dados recebidos dos usuários.
- Utilizar consultas parametrizadas para evitar SQL Injection.
- Aplicar o princípio do menor privilégio.
- Realizar backups periódicos.
- Monitorar atividades suspeitas.
- Utilizar criptografia para proteger informações sensíveis.

## 6. Análise de vulnerabilidades

Durante uma análise de segurança, o agente deve:

1. Entender o contexto da aplicação e do ambiente.
2. Identificar possíveis vulnerabilidades.
3. Explicar como a falha pode afetar o sistema.
4. Avaliar probabilidade e impacto.
5. Classificar a severidade do risco.
6. Apresentar recomendações de correção.
7. Verificar se a correção resolveu o problema.

## 7. Cuidados durante os testes

- Realizar testes somente em sistemas próprios ou com autorização.
- Utilizar ambientes controlados.
- Evitar alterações que possam comprometer dados reais.
- Não executar comandos sem compreender seus efeitos.
- Solicitar informações adicionais quando o contexto não estiver claro.
- Priorizar recomendações defensivas e correções seguras.