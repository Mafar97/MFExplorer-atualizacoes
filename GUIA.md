# Guia do MFRExplorer

O MFRExplorer é um explorador de arquivos para Windows. Ele funciona junto com o Explorador do Windows, sem substituir nada. Se um dia você desinstalar, o Windows fica exatamente como era.

## 1. Instalar e atualizar

**Instalar:** baixe o instalador na [página de versões](https://github.com/Mafar97/MFExplorer-atualizacoes/releases/latest) e dê dois cliques nele. Se aparecer "O Windows protegeu o computador", clique em **Mais informações › Executar assim mesmo**. O aviso aparece porque o programa é novo e não tem assinatura paga.

**Atualizar:** você não precisa desinstalar nada.
- Ao abrir, o programa confere sozinho se existe versão nova e avisa com um ponto azul em **Atualizar** (canto de baixo da barra lateral).
- Abra **Atualizar** › **Baixar atualização** › **Reiniciar e atualizar**. Leva poucos segundos e suas abas, favoritos e configurações continuam iguais.
- Em **Atualizar › Opções**, dá para ligar o download automático.
- Se receber um instalador .exe novo, use **Atualizar a partir de um arquivo**.

## 2. A tela

- **Topo:** as abas, como no navegador.
- **Barra de ferramentas:** Novo, Recortar, Copiar, Colar, Renomear, Compactar, Lixeira, Ordenar, modo de exibição, Filtros, Dois painéis e Prévia. O botão **⋯** tem o resto.
- **Barra lateral:** Início, Acesso rápido (Área de Trabalho, Downloads, Documentos, Imagens, Músicas, Vídeos), Favoritos, Discos (com barra de espaço usado), Etiquetas e Ferramentas.
- **Centro:** os arquivos. Acima ficam os botões voltar, avançar, pasta acima e atualizar, a barra de endereço e a busca.
- **Direita:** a prévia do arquivo selecionado.
- **Rodapé:** quantos itens existem, quantos estão selecionados e o tamanho, e a situação da busca instantânea.

## 3. Navegar

- **Abrir:** dois cliques numa pasta ou arquivo (em Configurações › Geral dá para mudar para um clique).
- **Voltar e avançar:** botões ← e → ao lado do endereço, os botões laterais do mouse, ou **Alt+←** e **Alt+→**.
- **Pasta acima:** botão ↑, **Alt+↑** ou **Backspace**.
- **Barra de endereço:** clique em qualquer parte do caminho para ir até ela. Clique na setinha **›** entre as pastas para ver as subpastas. Clique no espaço vazio da barra para digitar um caminho: ela sugere pastas enquanto você digita (Tab completa). Também aceita atalhos como `downloads`, `documentos` ou `%userprofile%`.
- **Início:** mostra a saudação, a busca grande, o acesso rápido, os discos, favoritos e pastas e arquivos recentes.

## 4. Abas e dois painéis

- **Nova aba:** botão **+** ou **Ctrl+T**. **Fechar:** o **X** da aba, **Ctrl+W** ou clique com o botão do meio na aba.
- **Abrir pasta em nova aba:** botão do meio do mouse na pasta, ou **Ctrl+Enter**.
- **Reordenar:** arraste a aba. **Reabrir aba fechada:** **Ctrl+Shift+T**.
- Botão direito na aba: duplicar, fechar as outras, fechar as da direita.
- **Dois painéis:** botão **Dois painéis** ou **F3**. Cada lado navega sozinho. Arraste arquivos de um lado para o outro, ou use **F6** (copiar para o outro lado) e **Shift+F6** (mover).
- Arraste arquivos para cima de uma aba e espere um pouco: a aba abre e você solta dentro dela.
- Ao fechar, o programa lembra suas abas e abre do mesmo jeito na próxima vez.

## 5. Buscar e filtrar

- **Busca instantânea:** o programa guarda uma lista com o nome de todos os arquivos do computador e acha qualquer coisa em milissegundos, como o Everything. Na primeira vez ele leva alguns minutos montando a lista; o rodapé mostra o progresso.
- **Buscar na pasta atual e subpastas:** digite na caixa **Buscar** em cima à direita (ou **Ctrl+F**).
- **Buscar no computador todo:** use a busca grande da tela Início, ou o botão **Buscar no computador todo** nos resultados.
- **Curingas:** `*.mp4` acha todos os vídeos MP4; `foto*2026` acha nomes que começam com "foto" e terminam com "2026". Várias palavras: `contrato pdf` acha nomes com as duas.
- **Filtros:** botão **Filtros**, depois escolha Tipo (imagens, vídeos, músicas, documentos, código, compactados, programas, pastas), Tamanho, Data e Etiqueta.
- Em **Configurações › Busca** você escolhe onde procurar, exclui pastas e reconstrói a lista.

## 6. Ver os arquivos

- **Modos:** Lista com detalhes (**Ctrl+1**), Ícones (**Ctrl+2**) e Galeria com fotos grandes (**Ctrl+3**).
- **Tamanho dos ícones:** **Ctrl +** e **Ctrl −**.
- **Ordenar:** clique no título da coluna (Nome, Modificado em, Tipo, Tamanho) ou use **Ordenar**.
- **Prévia (Alt+P):** mostra imagens, vídeos e músicas tocando, PDF, textos, código com cores, Markdown, e o que tem dentro de ZIP e RAR, além de tamanho, datas e dimensões.
- **Fotos em tela cheia:** selecione uma imagem e aperte **Espaço** (ou clique na prévia). Setas passam as fotos, a roda do mouse dá zoom e Esc fecha.
- **Itens ocultos:** **Ctrl+H** mostra ou esconde.

## 7. Selecionar

- **Clique:** um item. **Ctrl+clique:** vários soltos. **Shift+clique:** um intervalo.
- **Arrastar no espaço vazio:** desenha um retângulo que seleciona.
- **Ctrl+A:** tudo. **Ctrl+I:** inverter seleção.
- **Teclado:** setas, Home, End, Page Up e Page Down. Digite as primeiras letras de um nome para pular até ele.

## 8. Mexer em arquivos

- **Copiar, recortar, colar:** **Ctrl+C**, **Ctrl+X**, **Ctrl+V**, ou arraste. Arrastar no mesmo disco move; para outro disco copia. Segure **Ctrl** para forçar copiar e **Shift** para forçar mover.
- Também funciona arrastar entre o MFRExplorer e outros programas (Explorador do Windows, navegador, WhatsApp, etc.).
- **Fila de cópia:** cópias e movimentações entram numa fila com velocidade, tempo restante e botões **Pausar**, **Retomar** e **Cancelar**. Abra com **Ctrl+J** ou clicando no aviso do rodapé.
- **Quando já existe um arquivo com o mesmo nome:** por padrão mantém os dois. Mude em Configurações › Geral (substituir ou pular).
- **Nova pasta:** **Ctrl+Shift+N**. **Novo arquivo:** botão **Novo** (texto, Markdown, HTML).
- **Renomear:** **F2**.
- **Excluir:** **Delete** manda para a Lixeira; **Shift+Delete** apaga para sempre (pede confirmação).
- **Copiar caminho:** **Ctrl+Shift+C**.
- **Botão direito** num item mostra tudo: abrir com, copiar ou mover para outra pasta, abrir no Explorador do Windows, abrir terminal, propriedades e mais.

## 9. Renomear em massa

Selecione vários itens e aperte **F2** (ou **Ctrl+Shift+R**). A janela mostra antes e depois de cada nome, e marca em vermelho nomes repetidos ou inválidos.
- **Procurar e trocar:** troca um texto por outro (aceita expressões regulares).
- **Adicionar texto:** no começo ou no final.
- **Numerar:** modelo como `Viagem Tóquio {n}`. Use `{n}` para o número, `{nome}` para o nome atual, `{data}` para a data e `{ext}` para a extensão. Escolha começo e número de dígitos.
- **Maiúsculas:** minúsculo, MAIÚSCULO, Primeira Letra, ou só a primeira.
- **Extensão:** deixar minúscula ou maiúscula, trocar ou remover.

## 10. ZIP e RAR

- **Compactar:** selecione e clique em **Compactar em ZIP** (ou **Ctrl+Shift+Z**).
- **Extrair:** botão direito no .zip ou .rar › **Extrair aqui** (**Ctrl+Shift+E**) ou **Extrair para…**.
- **Ver o conteúdo** sem extrair: selecione o arquivo e olhe a prévia.

## 11. Organizar: favoritos, cores e etiquetas

- **Favoritos:** botão direito numa pasta › **Adicionar aos favoritos** (ou **Ctrl+D**). Ficam na barra lateral; botão direito para tirar ou subir na lista.
- **Cor da pasta:** botão direito › **Cor da pasta** e escolha uma das cores ou qualquer outra.
- **Etiquetas:** botão direito › **Etiquetas** (Importante, Trabalho, Pessoal, Ideias, Japão, ou crie novas). Clique numa etiqueta na barra lateral para ver todos os itens dela, de pastas diferentes. Renomeie, troque a cor ou apague em Configurações › Etiquetas.

## 12. Ferramentas

- **Uso do disco:** mostra um mapa colorido com o que ocupa espaço. Clique num bloco para entrar na pasta; botão direito para abrir ou mandar para a Lixeira. Abra pela barra lateral, pelo ícone de gráfico no disco da tela Início, ou com botão direito numa pasta.
- **Arquivos duplicados:** escolha a pasta e o tamanho mínimo e clique em **Procurar duplicados**. Acha arquivos com conteúdo igual, mesmo com nomes diferentes. **Marcar todos menos o mais antigo** e depois **Enviar marcados para a Lixeira**.
- **Abrir terminal aqui:** **Ctrl+Shift+K**.

## 13. Deixar do seu jeito (Configurações › Aparência)

- **12 temas prontos:** Windows 11, Meia-noite, Sakura, Oceano, Floresta, Pôr do sol, Neon, Grafite, Café, Aurora, Neve e Doce.
- **Modo:** claro, escuro ou igual ao Windows.
- **Cor de destaque** e **cor padrão das pastas** (qualquer cor).
- **Estilo das pastas:** Fluent, Vidro, Plano ou Contorno. **Ícones dos arquivos:** do Windows ou coloridos por tipo.
- **Fundo:** efeito Mica ou Acrílico do Windows 11, degradê (com ângulo e opção animada), uma imagem sua (com desfoque e escurecer) ou cor sólida.
- **Transparência dos painéis** e **efeitos animados:** pétalas de sakura, neve, bolhas ou estrelas.
- **Efeito neon:** brilho na cor de destaque.
- **Layout:** densidade, tamanho dos ícones, cantos arredondados, fonte (inclusive japonesas), tamanho do texto, linhas zebradas, animações, largura da barra lateral e da prévia (também arrastando a borda).
- **Exportar e importar tema** para guardar ou trocar com amigos.

**Configurações › Geral:** página inicial, onde abre a nova aba, modo de exibição padrão, pastas antes dos arquivos, ocultos, extensões, miniaturas na lista, clique único, vídeos e som na prévia, confirmar exclusão e o que fazer com nomes repetidos.

## 14. Atalhos de teclado

Todos podem ser trocados em **Configurações › Atalhos de teclado**: clique no atalho e aperte as teclas novas.

| Ação | Atalho |
|---|---|
| Nova aba / fechar aba / reabrir aba | Ctrl+T / Ctrl+W / Ctrl+Shift+T |
| Próxima / anterior aba | Ctrl+Tab / Ctrl+Shift+Tab |
| Voltar / avançar / pasta acima | Alt+← / Alt+→ / Alt+↑ ou Backspace |
| Atualizar | F5 |
| Editar endereço | Ctrl+L |
| Buscar / buscar no computador todo | Ctrl+F / Ctrl+Shift+F |
| Copiar / recortar / colar | Ctrl+C / Ctrl+X / Ctrl+V |
| Lixeira / apagar para sempre | Delete / Shift+Delete |
| Renomear / renomear em massa | F2 / Ctrl+Shift+R |
| Nova pasta | Ctrl+Shift+N |
| Selecionar tudo / inverter | Ctrl+A / Ctrl+I |
| Lista / ícones / galeria | Ctrl+1 / Ctrl+2 / Ctrl+3 |
| Aumentar / diminuir ícones | Ctrl+= / Ctrl+- |
| Dois painéis / trocar de painel | F3 / Ctrl+→ |
| Copiar / mover para o outro painel | F6 / Shift+F6 |
| Prévia / foto em tela cheia | Alt+P / Espaço |
| Favoritar pasta | Ctrl+D |
| Copiar caminho | Ctrl+Shift+C |
| Compactar ZIP / extrair aqui | Ctrl+Shift+Z / Ctrl+Shift+E |
| Propriedades | Alt+Enter |
| Abrir terminal aqui | Ctrl+Shift+K |
| Mostrar ocultos | Ctrl+H |
| Fila de cópia | Ctrl+J |
| Configurações / Início | Ctrl+, / Alt+Home |

## 15. Perguntas comuns

- **Meus arquivos vão para a internet?** Não. O GitHub guarda só o código do programa e os instaladores. Suas fotos, documentos e pastas ficam só no seu computador.
- **A busca não acha um arquivo novo.** A lista se atualiza sozinha a cada 6 horas e sempre que você abre uma pasta. Para atualizar tudo agora: Configurações › Busca › **Reconstruir agora**.
- **Como desinstalar?** Configurações do Windows › Aplicativos › MFRExplorer › Desinstalar. O Explorador do Windows continua igual.
- **Onde ficam as configurações?** Configurações › Sobre › Pasta de configurações.
