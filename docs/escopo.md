# Escopo do MVP

## Abertura e navegação

1. Fixar o Taskbar Grid junto aos outros aplicativos na barra de tarefas do Windows.
2. Clicar com o botão esquerdo para abrir o painel compacto junto à barra.
3. Escolher um atalho na grade para abrir a URL no navegador padrão e fechar o painel.

O clique direito no ícone fixado usa o menu do Windows. O painel fecha ao pressionar Esc ou clicar fora. A grade permite navegar pelo teclado, mostra qual atalho está em foco e abre o item selecionado com Enter.

## Atalhos

Cada atalho tem um nome, uma URL e um ícone. A configuração permite adicionar, editar, remover e reordenar atalhos e fica salva localmente. O formato da configuração e a tecnologia do aplicativo serão definidos na implementação.

A grade pode reunir serviços diferentes. Por exemplo, o usuário pode colocar Gmail e Drive na mesma grade que GitHub e um painel interno.

## Critérios de aceite

- O ícone fixado abre a grade com um clique esquerdo, inclusive quando o launcher está fechado.
- Cada atalho mostra seu nome e ícone. O usuário consegue selecionar e abrir um item com o mouse ou pelo teclado.
- Uma URL HTTPS abre no navegador padrão do Windows, mesmo quando ele está fechado.
- Esc e clique fora fecham o painel sem abrir um atalho.
- Alterações de atalhos e de ordem aparecem na próxima vez que o painel abrir, inclusive após reiniciar o launcher.
