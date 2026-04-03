---
name: security-audit-skill
description: Realiza auditoria completa de segurança em skills do Claude. Analisa vulnerabilidades, documentação, proteção de dados pessoais (LGPD/GDPR), segurança de dados, práticas de segurança, e compliance. Use esta skill quando precisar avaliar a segurança de qualquer skill, verificar compliance de proteção de dados, auditar documentação de segurança, ou testar vulnerabilities em skills de terceiros.
---

# Security Audit Skill

Esta skill realiza auditoria completa de segurança em skills do Claude. Avalie sempre de forma objetiva e forneça evidências concretas para cada achado.

## Escopo da Auditoria

A auditoria deve cobrir os seguintes aspectos:

### 1. Vulnerabilidades de Segurança

Identifique e documente potenciais vulnerabilidades:

- **Injection Flaws**: SQL injection, command injection, XSS (cross-site scripting)
- **Authentication Issues**: Autenticação fraca, senhas hardcoded, tokens expostos
- **Authorization Problems**: Permissões excessivas, acesso não autorizado
- **Data Exposure**: Dados sensíveis expostos em logs, URLs, ou respostas
- **Crypto Issues**: Algoritmos fracos, chaves hardcoded, IV复用
- **Deserialização**: Código vulnerável a deserialização maliciosa
- **Security Misconfigurations**: Configurações inseguras, headers faltantes, CORS mal configurado
- **Dependency Vulnerabilities**: Bibliotecas desatualizadas com vulnerabilidades conhecidas

### 2. Análise de Documentação

Avalie a qualidade e completude da documentação:

- **README e SKILL.md**: Clareza das instruções, exemplos ausentes ou incompletos
- **Documentação de API**: Endpoints documentados, parâmetros, códigos de erro
- **Security Documentation**: Políticas de segurança, rated limiting, autenticação
- **Changelog**: Histórico de mudanças, versionamento
- **Examples**: Exemplos de uso, casos de teste
- **License**: Licença clara e apropriada

### 3. Proteção de Dados Pessoais (LGPD/GDPR)

Verifique conformidade com regulamentações de proteção de dados:

- **Coleta de Dados**: Quais dados são coletados, consentimento, finalidade
- **Armazenamento**: Como dados são armazenados, criptografia, retenção
- **Processamento**: Como dados são processados, base legal
- **Compartilhamento**: Se dados são compartilhados, com quem, salvaguardas
- **Direitos do Titular**: Mecanismos para exercer direitos (acesso, correção, exclusão)
- **Anonimização/Pseudonimização**: Técnicas de proteção aplicadas
- **Data Retention**: Política de retenção e descarte
- **Transferência Internacional**: Se há transferência de dados para outros países

### 4. Segurança de Dados

Avalie a proteção de dados em geral:

- **Encryption in Transit**: TLS/HTTPS, certificados válidos
- **Encryption at Rest**: Dados sensíveis criptografados
- **Key Management**: Chaves de criptografia gerenciadas adequadamente
- **Secrets Management**: API keys, senhas, tokens armazenados com segurança
- **Input Validation**: Validação de entrada, sanitização
- **Output Encoding**: Codificação adequada de saída
- **Error Handling**: Mensagens de erro não expõem informações sensíveis
- **Logging**: Logs não contêm dados sensíveis

### 5. Práticas de Segurança

Avalie as práticas gerais de segurança:

- **Authentication**: Métodos de autenticação seguros (OAuth 2.0, JWT com expiração, etc.)
- **Authorization**: Controle de acesso baseado em funções (RBAC), princípio do menor privilégio
- **Rate Limiting**: Limites de taxa para prevenir abuse
- **Input Validation**: Validação rigorosa de todos os inputs
- **Output Encoding**: Codificação adequada para prevenir injection
- **CSRF Protection**: Proteção contra Cross-Site Request Forgery
- **Session Management**: Gerenciamento seguro de sessões
- **Secure Coding Practices**: Práticas de codificação segura

### 6. Compliance e Best Practices

Verifique aderência a padrões e regulamentações:

- **OWASP Top 10**: Aderência às práticas do OWASP
- **NIST Guidelines**: Conformidade com guidelines NIST
- **ISO 27001**: Controles de segurança da informação
- **LGPD (Brasil)**: Conformidade com a Lei Geral de Proteção de Dados
- **GDPR (EU)**: Conformidade com General Data Protection Regulation
- **PCI-DSS**: Se relevante para dados de cartão de pagamento
- **SOC 2**: Controles de segurança e disponibilidade

## Processo de Auditoria

### Step 1: Coleta de Informações

1. Leia todos os arquivos da skill (SKILL.md, scripts, referências)
2. Identifique funcionalidades que envolvem dados sensíveis
3. Mapeie fluxos de dados
4. Identifique integrações externas

### Step 2: Análise de Vulnerabilidades

1. Execute análise estática do código
2. Verifique dependências e suas versões
3. Analise configurações de segurança
4. Teste inputs para validar sanitização
5. Verifique manejo de erros e exceções

### Step 3: Análise de Proteção de Dados

1. Identifique dados pessoais processados
2. Verifique base legal para processamento
3. Avalie mecanismos de consentimento
4. Check direitos do titular (quando aplicável)
5. Avalie políticas de retenção

### Step 4: Documentação e Reporting

1. Compile findings em formato estruturado
2. Forneça evidência concreta para cada achado
3. Classifique severidade (Crítica, Alta, Média, Baixa, Informativa)
4. Sugira remediation para cada issue
5. Forneça score geral de segurança

## Formato do Relatório

O relatório de auditoria deve seguir este formato:

```markdown
# Security Audit Report

## Executive Summary
- Skill Auditada: [nome]
- Data: [data]
- Overall Security Score: [X/10]
- Critical Issues: [n]
- High Issues: [n]
- Medium Issues: [n]
- Low Issues: [n]

## Vulnerabilidades Encontradas

### [ID-001] - [Título]
- **Severidade**: [Crítica/Alta/Média/Baixa/Informativa]
- **Categoria**: [Injection/Auth/Data/Config/etc]
- **Descrição**: [descrição detalhada]
- **Evidência**: [código ou exemplo concreto]
- **Impacto**: [impacto potencial]
- **Remediação**: [sugestão de correção]

## Análise de Documentação

### Pontos Fortes
- [ponto 1]
- [ponto 2]

### Pontos Fracos
- [ponto 1]
- [ponto 2]

## Conformidade LGPD/GDPR

### Dados Pessoais Processados
- [dado 1]
- [dado 2]

### Avaliação de Conformidade
- [item 1]: [Conformidade/Parcial/Não conforme]
- [item 2]: [Conformidade/Parcial/Não conforme]

## Recomendações Prioritárias

1. [recomendação mais prioritária]
2. [próxima recomendação]
3. [próxima recomendação]

## Conclusão
[resumo geral e próximos passos]
```

## Classificação de Severidade

- **Crítica**: Exploração imediata possível, perda de dados ou sistema comprometido
- **Alta**: Exploração possível com esforço significativo, impacto significativo
- **Média**: Exploração possível com esforço moderado, impacto limitado
- **Baixa**: Exploração difícil ou impacto mínimo
- **Informativa**: Melhoria recomendada, sem vulnerabilidade direta

## Checklist de Verificação

Use este checklist para cada área auditada:

### Vulnerabilidades
- [ ] Nenhuma credencial exposta no código
- [ ] Input validation presente em todas as entradas
- [ ] Output encoding adequado
- [ ] Queries parametrizadas (sem SQL injection)
- [ ] Autenticação robusta implementada
- [ ] Autorização verificada em cada endpoint
- [ ] Headers de segurança presentes
- [ ] Rate limiting implementado
- [ ] Logs não contêm dados sensíveis
- [ ] Erros não expõem stack traces

### Documentação
- [ ] SKILL.md completo e claro
- [ ] README com instruções de instalação
- [ ] Exemplos de uso presentes
- [ ] API documentada (se aplicável)
- [ ] Changelog mantido
- [ ] Licença clara

### Proteção de Dados
- [ ] Dados pessoais identificados
- [ ] Base legal estabelecida
- [ ] Consentimento obtido (se aplicável)
- [ ] Política de retenção definida
- [ ] Direitos do titular implementados
- [ ] Criptografia aplicada a dados sensíveis

### Compliance
- [ ] LGPD compliance verificado
- [ ] GDPR compliance verificado
- [ ] OWASP Top 10 considerado
- [ ] Security headers implementados
- [ ] HTTPS forçado (se aplicável)

## Testes de Segurança Recomendados

Para validar a segurança da skill, execute os seguintes testes:

1. **Input Fuzzing**: Envie inputs malformados e inválidos
2. **SQL Injection Test**: Tente SQL injection em inputs de banco
3. **XSS Test**: Tente scripts maliciosos em inputs
4. **Auth Bypass**: Tente acessar sem autenticação
5. **Privilege Escalation**: Tente acessar recursos de maior privilégio
6. **Data Exposure**: Verifique dados expostos em responses
7. **Dependency Check**: Verifique vulnerabilidades conhecidas em dependências

## Considerações Específicas por Tipo de Skill

### Skills que processam dados de usuários
- Verificar anonimização de dados
- Validar consentimento
- Avaliar retenção e exclusão

### Skills que fazem chamadas API
- Verificar autenticação OAuth/API keys
- Validar rate limiting
- Check TLS/certificados

### Skills de manipulação de arquivos
- Validar path traversal protection
- Verificar tipos de arquivo permitidos
- Avaliar storage seguro

### Skills de banco de dados
- Verificar SQL injection
- Validar prepared statements
- Avaliar acesso mínimo necessário

## Output

Após completar a auditoria, apresente:
1. Relatório estruturado em Markdown
2. Score de segurança (0-10)
3. Lista de issues por severidade
4. Recomendações priorizadas
5. Conclusão geral

Lembre-se: Seja objetivo, forneça evidências concretas, e sugira remediações práticas.
