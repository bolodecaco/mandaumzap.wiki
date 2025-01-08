# Lista de Transmissão

## 1. ID da Lista

### Classes de Equivalência
- Válido: UUID v4 válido
- Inválido: UUID inválido
- Inválido: Valor nulo
- Inválido: String não-UUID

### Análise de Valor Limite
- Inválido: String vazia
- Inválido: UUID v3
- Válido: UUID v4
- Inválido: String aleatória

## 2. Título da Lista

### Classes de Equivalência
- Válido: String entre 3 e 50 caracteres
- Inválido: String vazia ou nula
- Inválido: String com mais de 50 caracteres
- Inválido: String com menos de 3 caracteres

### Análise de Valor Limite
- Inválido: String vazia ("")
- Inválido: 2 caracteres
- Válido: 3 caracteres
- Válido: 50 caracteres
- Inválido: 51 caracteres

## 3. Chats da Lista

### Classes de Equivalência
- Válido: Lista com 1 a 1000 chats
- Inválido: Lista vazia
- Inválido: Lista com mais de 1000 chats
- Válido: Chats com IDs válidos
- Inválido: Chats com IDs inválidos

### Análise de Valor Limite
- Inválido: 0 chats
- Válido: 1 chat
- Válido: 1000 chats
- Inválido: 1001 chats

## Matriz de Casos de Teste

| ID | Caso de Teste | Dados de Entrada | Resultado Esperado |
|----|---------------|------------------|-------------------|
| TC001 | Lista válida mínima | UUID v4, Título: "ABC", 1 chat | Sucesso |
| TC002 | Lista válida máxima | UUID v4, Título: [50 chars], 1000 chats | Sucesso |
| TC003 | UUID inválido | UUID inválido, Título: "Test", 1 chat | Erro |
| TC004 | Título curto | UUID v4, Título: "AB", 1 chat | Erro |
| TC005 | Título longo | UUID v4, Título: [51 chars], 1 chat | Erro |
| TC006 | Sem chats | UUID v4, Título: "Test", 0 chats | Erro |
| TC007 | Excesso de chats | UUID v4, Título: "Test", 1001 chats | Erro |
| TC008 | Chat ID inválido | UUID v4, Título: "Test", Chat com ID inválido | Erro |
| TC009 | Remoção de chat | UUID v4, Título: "Test", Remover chat existente | Sucesso |
| TC010 | Atualização de título | UUID v4, Novo título: "Updated", 1 chat | Sucesso |

## Modelo de Relatório de Execução de Teste

| ID do Caso de Teste | Data de Execução | Executado Por | Status | Observações |
|---------------------|------------------|---------------|---------|-------------|
| TC001 | DD/MM/AAAA | [Testador] | [Passou/Falhou] | [Notas] |


# Criação de Rotinas

## 1. Título da Rotina

### Classes de Equivalência
- Válido: String entre 3 e 100 caracteres
- Inválido: String vazia ou nula
- Inválido: String com mais de 100 caracteres
- Inválido: String com menos de 3 caracteres

### Análise de Valor Limite
- Inválido: String vazia ("")
- Inválido: 2 caracteres
- Válido: 3 caracteres
- Válido: 100 caracteres
- Inválido: 101 caracteres

## 2. Seleção de Chat/Lista

### Classes de Equivalência
- Válido: Pelo menos um chat/lista selecionado
- Inválido: Nenhum chat/lista selecionado
- Válido: Múltiplos chats/listas selecionados
- Inválido: Chat/lista excluído ou inválido

### Análise de Valor Limite
- Inválido: 0 chats selecionados
- Válido: 1 chat selecionado
- Válido: Máximo de chats permitidos (ex: 50)
- Inválido: Excedendo máximo de chats permitidos

## 3. Conteúdo da Mensagem

### Classes de Equivalência
- Válido: Mensagem de texto (1-4096 caracteres)
- Inválido: Mensagem vazia
- Inválido: Mensagem excedendo tamanho máximo
- Válido: Mensagem com caracteres especiais
- Válido: Mensagem com anexo de mídia

### Análise de Valor Limite
- Inválido: 0 caracteres
- Válido: 1 caractere
- Válido: 4096 caracteres
- Inválido: 4097 caracteres

## 4. Período de Repetição

### Classes de Equivalência
- Válido: Diário
- Válido: Semanal
- Válido: Mensal
- Válido: Intervalo personalizado (1-365 dias)
- Inválido: Formato de período inválido
- Inválido: Datas passadas

### Análise de Valor Limite
- Inválido: 0 dias
- Válido: 1 dia
- Válido: 365 dias
- Inválido: 366 dias

## Matriz de Casos de Teste

| ID | Caso de Teste | Dados de Entrada | Resultado Esperado |
|----|---------------|------------------|-------------------|
| TC001 | Rotina válida com valores mínimos | Título: "ABC", 1 chat, Mensagem: "Teste", Período: Diário | Sucesso |
| TC002 | Rotina válida com valores máximos | Título: [100 chars], 50 chats, Mensagem: [4096 chars], Período: 365 dias | Sucesso |
| TC003 | Título inválido (muito curto) | Título: "AB", 1 chat, Mensagem: "Teste", Período: Diário | Erro |
| TC004 | Título inválido (muito longo) | Título: [101 chars], 1 chat, Mensagem: "Teste", Período: Diário | Erro |
| TC005 | Nenhum chat selecionado | Título: "Teste", 0 chats, Mensagem: "Teste", Período: Diário | Erro |
| TC006 | Mensagem inválida (vazia) | Título: "Teste", 1 chat, Mensagem: "", Período: Diário | Erro |
| TC007 | Período inválido (0 dias) | Título: "Teste", 1 chat, Mensagem: "Teste", Período: 0 dias | Erro |
| TC008 | Período inválido (data passada) | Título: "Teste", 1 chat, Mensagem: "Teste", Período: [Data passada] | Erro |
| TC009 | Caracteres especiais na mensagem | Título: "Teste", 1 chat, Mensagem: "Teste @#$%¨&*()", Período: Diário | Sucesso |
| TC010 | Anexo de mídia | Título: "Teste", 1 chat, Mensagem: "Teste" + imagem.jpg, Período: Semanal | Sucesso |

## Modelo de Relatório de Execução de Teste

| ID do Caso de Teste | Data de Execução | Executado Por | Status | Observações |
|---------------------|------------------|---------------|---------|-------------|
| TC001 | DD/MM/AAAA | [Testador] | [Passou/Falhou] | [Notas] |

# Casos de Teste - Módulo de Mensagens

## 1. Envio de Mensagem

### Classes de Equivalência
- Válido: Mensagem com destinatário válido
- Válido: Mensagem com conteúdo dentro do limite
- Inválido: Mensagem sem destinatário
- Inválido: Mensagem para destinatário inexistente
- Inválido: Mensagem deletada

### Análise de Valor Limite
- Inválido: Mensagem vazia
- Válido: Mensagem com 1 caractere
- Válido: Mensagem com 4096 caracteres
- Inválido: Mensagem com 4097 caracteres

## 2. Anexos de Mídia

### Classes de Equivalência
- Válido: Imagens (jpg, png, gif)
- Válido: Documentos (pdf, doc, txt)
- Válido: Áudio (mp3, wav)
- Inválido: Formato não suportado
- Inválido: Arquivo muito grande

### Análise de Valor Limite
- Inválido: 0 MB
- Válido: 1 MB
- Válido: 16 MB
- Inválido: > 16 MB

## Matriz de Casos de Teste

| ID | Caso de Teste | Dados de Entrada | Resultado Esperado |
|----|---------------|------------------|-------------------|
| MSG001 | Envio de mensagem de texto válida | Destinatário: válido, Mensagem: "Teste" | Sucesso |
| MSG002 | Envio de mensagem sem destinatário | Destinatário: null, Mensagem: "Teste" | Erro |
| MSG003 | Envio de mensagem muito grande | Destinatário: válido, Mensagem: [4097 chars] | Erro |
| MSG004 | Envio de imagem válida | Destinatário: válido, Arquivo: image.jpg (2MB) | Sucesso |
| MSG005 | Envio de arquivo muito grande | Destinatário: válido, Arquivo: video.mp4 (20MB) | Erro |

## Modelo de Relatório de Execução de Teste

| ID do Caso de Teste | Data de Execução | Executado Por | Status | Observações |
|---------------------|------------------|---------------|---------|-------------|
| TC001 | DD/MM/AAAA | [Testador] | [Passou/Falhou] | [Notas] |


# Casos de Teste - Funcionalidades de Chat

## 1. Criação/Seleção de Chat

### Classes de Equivalência
- Válido: Chat individual
- Válido: Chat em grupo
- Válido: Lista de transmissão
- Inválido: Chat bloqueado
- Inválido: Chat inexistente

### Análise de Valor Limite
- Inválido: 0 participantes
- Válido: 2 participantes (chat individual)
- Válido: 256 participantes (máximo grupo)
- Inválido: 257 participantes

## 2. Envio de Mensagens

### Classes de Equivalência
- Válido: Mensagem de texto (1-4096 caracteres)
- Válido: Mensagem com mídia (imagem/vídeo/áudio)
- Válido: Mensagem com documento
- Inválido: Mensagem vazia
- Inválido: Mensagem muito longa

### Análise de Valor Limite
- Inválido: 0 caracteres
- Válido: 1 caractere
- Válido: 4096 caracteres
- Inválido: 4097 caracteres

## 3. Tipos de Mídia

### Classes de Equivalência
- Válido: Imagens (jpg, png, gif)
- Válido: Vídeos (mp4, avi)
- Válido: Áudios (mp3, wav)
- Válido: Documentos (pdf, doc, docx)
- Inválido: Formato não suportado
- Inválido: Arquivo muito grande

### Análise de Valor Limite
- Inválido: 0 MB
- Válido: 1 MB
- Válido: 16 MB (máximo para mídia)
- Inválido: 16.1 MB

## Matriz de Casos de Teste

| ID | Caso de Teste | Dados de Entrada | Resultado Esperado |
|----|---------------|------------------|-------------------|
| CT001 | Criar chat individual | Contato válido | Sucesso |
| CT002 | Criar grupo | 3 contatos válidos | Sucesso |
| CT003 | Exceder limite de grupo | 257 contatos | Erro |
| CT004 | Enviar mensagem texto | "Olá mundo" | Sucesso |
| CT005 | Enviar mensagem vazia | "" | Erro |
| CT006 | Enviar mensagem longa | [4097 caracteres] | Erro |
| CT007 | Enviar imagem válida | foto.jpg (2MB) | Sucesso |
| CT008 | Enviar arquivo grande | video.mp4 (17MB) | Erro |
| CT009 | Enviar formato inválido | arquivo.exe | Erro |
| CT010 | Mensagem para chat bloqueado | "Teste" para chat bloqueado | Erro |

## 4. Especificações de Mídia

### Imagens
- Formatos: JPG, PNG, GIF
- Tamanho máximo: 16MB
- Resolução máxima: 5000x5000px

### Vídeos
- Formatos: MP4, AVI
- Tamanho máximo: 16MB
- Duração máxima: 3 minutos

### Áudios
- Formatos: MP3, WAV, OGG
- Tamanho máximo: 16MB
- Duração máxima: 5 minutos

### Documentos
- Formatos: PDF, DOC, DOCX, XLS, XLSX
- Tamanho máximo: 16MB

## Modelo de Relatório de Execução

| ID do Caso de Teste | Data de Execução | Executado Por | Status | Observações |
|---------------------|------------------|---------------|---------|-------------|
| CT001 | DD/MM/AAAA | [Testador] | [Passou/Falhou] | [Notas] |
