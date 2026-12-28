# Simulados FGV — site

Site estático clicável estilo TEC para estudo pessoal de Alan.
Um clique marca, dois cliques riscam/desriscam, cronômetro, confiança
Certeza/Dúvida/Chute, correção com gabarito oficial e fonte por questão.

Simulado atual: Direito Tributário, RFB 2023, Auditor-Fiscal, tarde,
Tipo 1 Branca, questões 25–34 (páginas 8–10 do caderno FGV), gabarito
definitivo. Transcrição conferida contra o PDF oficial em 2026-12-28.

## Envio automático do resultado

Ao finalizar, o site envia um JSON com respostas, confiança e tempo para
`resultados/` do repositório privado `alnroberto/simulados-fgv`, via API
do GitHub. O token é colado uma vez por Alan no site e fica salvo apenas
no navegador dele (localStorage) — nunca neste código. Token fine-grained
limitado a esse único repositório, Contents leitura/escrita.
Fallback: botão "Copiar código de resultado" para colar no WhatsApp.

Muse lê `resultados/` nas rotinas, registra no painel interno
Simulados FGV, classifica os erros e agenda revisão +7/+21 dias.

## Publicação

GitHub Pages a partir deste repositório (branch main, raiz).
Nenhuma credencial, dado pessoal ou PDF do banco de provas neste site:
só questões de prova pública já aplicadas, com fonte declarada.
