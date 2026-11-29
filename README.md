# 🎬 Videoteca

Página para organizar vídeos do YouTube por **cadeira → tema**, com descrição breve, marcas de tempo ("saltar para 2:58"), estado (por ver / a ver / visto) e pesquisa.

**Abrir:** https://lucaslopeslacerda.github.io/videos/

## O que faz
- Cadeiras (FEELE, MATE1, TCIRC…) com temas/playlists dentro, e barra de progresso
- Cada vídeo: miniatura, título automático, descrição, etiquetas e marcas de tempo clicáveis
- Ver o vídeo na própria página e acrescentar marcas no minuto em que estás (botão ＋)
- Colar vários links de uma vez (um por linha)
- Filtros por estado e por etiqueta, pesquisa em tudo
- Sincronização entre iPad e Mac através deste repositório (ficheiro `dados/playlists.json`)
- **Notas da aula** com IA: o Gemini vê o vídeo e faz resumo, fórmulas e marcas de tempo (acrescentadas sozinhas ao vídeo)
- **Perguntas sobre o vídeo**: perguntas de treino com o minuto onde a matéria aparece, e uma conversa para tirar dúvidas sobre o vídeo
- **Copiar para o Obsidian**: notas, marcas e perguntas em Markdown
- Exportar/importar cópia de segurança (ex.: guardar no OneDrive)

## Sincronizar iPad e Mac
⚙️ Definições → colar um token do GitHub (fine-grained, só para o repositório `videos`, permissão **Contents: Read and write**). Uma vez em cada dispositivo. As instruções completas estão dentro da página.

## IA
⚙️ Definições → escolhe o Gemini (gratuito ou pago) e cola a chave. Só o Gemini vê vídeos do YouTube, e só vídeos públicos. Usa o mesmo `js/ia.js` do Painel de Estudo e do site de Matemática.

## No iPad
Safari → Partilhar → **Adicionar ao ecrã principal**, para abrir como uma app.
