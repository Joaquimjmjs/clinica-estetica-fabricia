# Stitch MCP - Modelo Landing Page Clínica de Estética

## Visão Geral

Este documento mostra como usar o Stitch MCP para gerar designs e código para a landing page da Clínica de Estética Fabrícia Queiroz.

## Configuração MCP Atual

```json
{
    "mcpServers": {
        "stitch": {
            "command": "npx",
            "args": [
                "-y",
                "@_davideast/stitch-mcp",
                "proxy"
            ]
        }
    }
}
```

## Fluxo de Trabalho

### 1. Inicialização (Primeira vez)

```bash
# Autenticação e setup
npx @_davideast/stitch-mcp init
```

### 2. Comandos CLI Úteis

```bash
# Listar projetos
npx @_davideast/stitch-mcp view --projects

# Visualizar projeto específico
npx @_davideast/stitch-mcp view --project <project-id> --screen <screen-id>

# Servir localmente para preview
npx @_davideast/stitch-mcp serve -p <project-id>
```

## Ferramentas MCP (Virtual Tools)

### build_site

Constrói um site Astro mapeando telas para rotas:

```json
{
  "projectId": "123456",
  "routes": [
    { "screenId": "hero", "route": "/" },
    { "screenId": "tratamentos", "route": "/tratamentos" },
    { "screenId": "depoimentos", "route": "/depoimentos" },
    { "screenId": "contato", "route": "/contato" }
  ]
}
```

### get_screen_code

Obtém o código HTML de uma tela específica:

```json
{
  "projectId": "123456",
  "screenId": "hero"
}
```

### get_screen_image

Obtém screenshot de uma tela como base64:

```json
{
  "projectId": "123456",
  "screenId": "hero"
}
```

## Estrutura de Telas Sugerida

Para a Clínica de Estética Fabrícia Queiroz, criar as seguintes telas no Stitch:

| Tela | screenId | Rota | Descrição |
|------|----------|------|-----------|
| Home | home | / | Landing principal com hero, benefícios, CTA |
| Tratamentos | tratamentos | /tratamentos | Lista de procedimentos |
| Depoimentos | depoimentos | /depoimentos | Prova social |
| Contato | contato | /contato | Formulário e informações |

## Prompt para Gerar no Stitch

```
Crie um design de landing page para clínica de estética chamada "Fabrícia Queiroz".

Estilo:
- Elegante e sofisticado
- Cores: rose gold (#D4A574), branco soft, dourado (#C9A962)
- Tipografia: Playfair Display para títulos, Lato para corpo
- Layout moderno com sections bem definidas

Seções necessárias:
1. Hero com frase de impacto e CTA
2. Seção de problemas/dores da cliente
3. Grid de tratamentos com imagens
4. Depoimentos com fotos
5. Sobre a profissional
6. FAQ
7. CTA final para agendamento
8. Footer com contato

O design deve ser responsivo (mobile-first) e ter animações sutis.
```

## Após Gerar o Design

```bash
# 1. Visualizar no navegador
npx @_davideast/stitch-mcp serve -p <project-id>

# 2. Baixar código de uma tela específica
npx @_davideast/stitch-mcp tool get_screen_code -d '{
  "projectId": "123456",
  "screenId": "home"
}'

# 3. Gerar site Astro completo
npx @_davideast/stitch-mcp tool build_site -d '{
  "projectId": "123456",
  "routes": [
    { "screenId": "home", "route": "/" },
    { "screenId": "tratamentos", "route": "/tratamentos" }
  ]
}'
```

## Integração com opencode

Após configurar o MCP stitch, você pode pedir ao opencode:

> "Use o Stitch MCP para gerar o design da landing page da Clínica de Estética Fabrícia Queiroz com base na skill landing-page."

O agente terá acesso às ferramentas do Stitch para:
1. Listar projetos existentes
2. Criar/visualizar telas
3. Baixar código HTML gerado
4. Construir site Astro a partir dos designs

## Notas

- O Stitch usa Gemini para gerar designs a partir de prompts
- O código gerado é HTML/CSS que pode ser integrado em qualquer projeto
- Para customização avançada, combine o código do Stitch com a skill landing-page
