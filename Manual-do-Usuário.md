# Manual do Usuário do Police Transcriber

Bem-vindo ao Police Transcriber, uma ferramenta offline para transcrição de arquivos .mp3 e detecção de linguagem sensível ou ilícita usando transcrição alimentada por IA do modelo Whisper. Este manual fornece instruções passo a passo para usar os recursos da aplicação.

## Primeiros Passos

1. **Iniciar a Aplicação**:
   - Após instalar as dependências (veja [README](https://github.com/andreipa/police-transcriber#installation)), execute:
     ```bash
     python main.py
     ```
   - A tela de inicialização aparece enquanto o modelo Whisper é carregado.

2. **Janela Principal**:
   - A janela principal exibe opções para selecionar um arquivo .mp3, gerenciar a fila de transcrição e iniciar a transcrição.

## Transcrevendo Arquivos de Áudio

1. **Selecionar um Arquivo MP3**:
   - Clique em **Selecionar Arquivo** ou vá em **Arquivo > Selecionar Arquivo...**.
   - Escolha um arquivo .mp3 no seu computador.
   - O arquivo é adicionado à fila de transcrição na lista.

2. **Iniciar a Transcrição**:
   - Certifique-se de que a fila contém pelo menos um arquivo e o modelo está disponível (verifique a barra de status: “Modelo carregado: [modelo]”).
   - Clique em **Iniciar Transcrição**.
   - Acompanhe o progresso pela barra de progresso e pelo tempo decorrido.
   - Cancele a transcrição clicando em **Parar**, se necessário.

3. **Visualizar Resultados da Transcrição**:
   - As transcrições são salvas na pasta `output/` como arquivos de texto (ex.: `nome_do_arquivo-DD-MM-YYYY.txt`).
   - Uma janela de resumo exibe o número de palavras sensíveis detectadas por arquivo.
   - Clique em **Abrir** no resumo para visualizar o arquivo de transcrição no editor de texto padrão.

## Editando Palavras Sensíveis

1. **Abrir o Editor de Palavras**:
   - Vá em **Editar > Editar Palavras Sensíveis...**.
   - A janela exibe a lista de palavras sensíveis armazenadas em `data/sensible_words.txt`.

2. **Gerenciar Palavras Sensíveis**:
   - **Adicionar**: Clique em **Adicionar**, insira uma palavra e confirme.
   - **Editar**: Selecione uma palavra, clique em **Editar**, atualize-a e confirme.
   - **Remover**: Selecione uma palavra e clique em **Remover**.
   - Clique em **Salvar** para salvar as alterações ou **Cancelar** para descartá-las.

## Configurando Opções

1. **Abrir a Janela de Configurações**:
   - Vá em **Ferramentas > Opções...**.
   - Configure opções como o modelo Whisper (ex.: base, small, medium, large-v2), nível de log, pasta de saída e verificação de atualizações.

2. **Salvar Configurações**:
   - Clique em **Salvar** para aplicar as alterações.
   - Alterações no modelo podem exigir a reinicialização da aplicação (uma notificação aparecerá).

## Recursos Adicionais

- **Fazer Backup das Transcrições**:
   - Vá em **Ferramentas > Fazer Backup das Transcrições...**.
   - Salve um arquivo ZIP com todas as transcrições em `output/`, que são então excluídas da pasta.

- **Visualizar Logs**:
   - Acesse **Abrir Log** ou **Abrir Debug Log** em **Ferramentas** para ver `logs/app.log` ou `logs/debug.log` para solução de problemas.

- **Verificar Atualizações**:
   - Ative na janela de configurações para receber notificações sobre novas versões (ex.: pela barra de status).

## Solução de Problemas

- **Modelo Não Carregado**:
   - Certifique-se de que o modelo selecionado (ex.: large-v2) está em `models/[modelo]/`. Execute o aplicativo para iniciar o download, se necessário.
- **Falha na Transcrição**:
   - Verifique os detalhes do erro em `logs/app.log` ou `logs/debug.log`.
   - Confirme que o arquivo .mp3 é válido e os arquivos do modelo existem.
- **Configurações Não Salvas**:
   - Verifique se `config.json` tem permissão de escrita no diretório do projeto.
- **Precisa de Ajuda?**:
   - Use o menu **Ajuda > Ajuda Online...** ou visite [Discussões no GitHub](https://github.com/andreipa/police-transcriber/discussions).

---

*Última atualização para a versão v1.0.0-beta*