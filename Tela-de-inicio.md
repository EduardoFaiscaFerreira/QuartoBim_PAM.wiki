### **TELA DE INICIO**
***
![Captura de tela 2024-10-30 234552](https://github.com/user-attachments/assets/9f53d918-bb42-404d-bbc3-d769e522cc0b)

***

### Finalidade da Tela:
Esta tela é destinada a exibir uma galeria de imagens relacionadas ao Corinthians, com foco em capturar a paixão e a emoção dos torcedores. Nela, o usuário pode navegar por fotos de torcidas organizadas, momentos históricos e o ambiente do estádio. A barra de pesquisa possibilita a busca por conteúdo específico.

Widgets Utilizados
Logo do Corinthians (parte superior da tela)

Widget: Image
Classe/Atributo/Método: LogoWidget, com atributo logoCorinthians
Texto "Paixão que nunca acaba!"

Widget: Text
Classe/Atributo/Método: TextWidget, com atributo fraseMotivacional
O conteúdo virá do objeto AppTexts (AppTexts.fraseMotivacional).
Barra de Pesquisa

Widget: TextField
Classe/Atributo/Método: SearchBar, com métodos onSearch(query: String) e updateSearchResults
A entrada do usuário será manipulada pelo método onSearch.
Ícone de Pesquisa

Widget: IconButton
Classe/Atributo/Método: IconSearch, com ação onPressed: searchContent()
Título "Galeria"

Widget: Text
Classe/Atributo/Método: TextWidget, com atributo tituloGaleria
O conteúdo virá do objeto AppTexts (AppTexts.tituloGaleria).
Imagens da Galeria

Widget: CarouselSlider (um carrossel de imagens)
Classe/Atributo/Método: ImageGalleryCarousel, com lista galleryImages
As imagens serão carregadas do atributo GalleryImages.list.
Barra de Navegação Inferior (com cinco ícones)

Widget: BottomNavigationBar
Classe/Atributo/Método: BottomNavBar, com itens navItems
Cada ícone representa uma seção: historiaIcon, noticiasIcon, titulosIcon, torcidasIcon, cinemaIcon.