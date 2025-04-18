# Protótipo
https://github.com/user-attachments/assets/ad62c214-5a00-4124-9431-bfcd60ac024b

## Tela Inicial:
![WhatsApp Image 2025-04-17 at 6 25 37 PM](https://github.com/user-attachments/assets/7437d2fa-7c03-47ae-9ed9-ecd4c06cbc19)
<br/>
### Widgets Utilizados:
* Scaffold (Define o layout da página)
* AppBar (Cria a barra do topo que contém o nosso nome um botão para pesquisar)
* IconButton (Coloca o ícone de lupa como um botão)
* Column  (Dispõe o conteúdo do aplicativo em colunas)
* Text  (Coloca o texto na tela)
* ListView 
* Image  (Coloca as imagens)
* GestureDetector  (Possibilita o clique no card para abrir outra tela)
* ElevatedButton (Cria o botão que direciona para a tela do gênero do filme)

## Tela do Filme:
![telaFilme](https://github.com/user-attachments/assets/3b405f1f-2fb0-4bdd-9f0f-2f68dfebfef5)
<br/>
### Widgets Utilizados:
* Scaffold  
* AppBar  
* Column  
* Image  
* Text  
* Padding  (Ajusta as distâncias entre os widgets)
* SingleChildScrollView  (Possibilita a rolagem do conteúdo)
* RichText (Exibe o título do filme de forma mais estilizada do que um texto convencional)

## Tela de Histórico do Gênero:
![historico](https://github.com/user-attachments/assets/e5ea1d34-330e-47ee-be1c-05f78dcf1419)
<br>
### Widgets Utilizados:
* Scaffold  
* AppBar  
* SingleChildScrollView  
* Column  
* Text

## Tela de Filmes de Destaque
![filmesDestaque](https://github.com/user-attachments/assets/f731bcfb-b51d-4560-9a21-91251afe8ffd)
<br>
### Widgets Utilizados:
- Scaffold  
- AppBar  
- SingleChildScrollView  
- Column  
- Text

# Explicação dos widgets:

### Scaffold  
É a estrutura principal da tela. Permite organizar os elementos visuais com facilidade.

### AppBar  
É a barra no topo da tela que normalmente contém o título da página e ações como ícones de busca. Ajuda na navegação e identificação da seção atual do app.

### IconButton  
Botão com ícone . 

### Column  
Organiza seus widgets filhos de forma vertical . É usado para estruturar blocos de texto, imagens ou listas em ordem vertical.

### Text  
Exibe textos simples na tela, como títulos, descrições e botões. 

### ListView  
Permite exibir uma lista de itens rolável. 

### Image  
Exibe uma imagem 

### GestureDetector  
Transforma qualquer widget em um elemento interativo. Ao envolver imagens ou blocos de texto com ele, é possível definir ações de toque, como navegar para outra tela.

### ElevatedButton  
Botão que se destaca na tela. Usado para chamadas importantes à ação, como "Descubra mais sobre o gênero Suspense".

### SingleChildScrollView  
Permite que todo o conteúdo da tela role verticalmente. Essencial para exibir textos longos ou várias seções sem cortar informações.

### RichText  
Permite estilizar partes diferentes de um mesmo parágrafo. Por exemplo, deixar "Ano de Lançamento:" em negrito e o ano normal. 

### Padding  
Adiciona espaçamento interno ao redor dos widgets. Serve para manter o conteúdo visualmente organizado e evitar que fique colado nas bordas da tela.
