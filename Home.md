#Welcome to the QuickFixTrayOpencode wiki!

### Entendendo a estrutura do QuickFixTrayOpencode

    folders
    files
    resources

### Acessando a estrutura formada por [folders, files e resources]

##### folders
     / buyfloat: esta pasta contém componente para aplicar uma caixa 
      flutuante com botão comprar, tal caixa será exibida após o usuário
      scrollar acessando o conteúdo abaixo do topo, sendo do raio de visão
      do botão comprar na página de produto 
      Seus files são: box_buy_float.js, bbf.html, product.html and b-b-float.scss


     / headfix: esta pasta contém componente frontal para development 
      de uma barra flutuante situada no topo. 
      Seus files são: hfx.js and headfix.scss


     / headfix: esta pasta contém componente para desenvolver blocos flutuantes, 
      usado geralmente para anúncios e/ou
      cadastro de emails 
      Seus files são: float_window.js, float_window.html, float-window.scss e float-window.css

     
     / styles: esta pasta fornecerá estilos pre-formatados podendo estes serem
      vinculados [linkados] via tag <head> do html, ou adequados a algum
      arquivo [file] com extensão, sass ou styl. As formatações contidas
      nesta pasta , servem para corrigir ou mesmo ter um recurso visual
      adequado para ser usado na loja em algum Tema do TrayOpenCode.

##### files
     / gulpfile.js: este arquvio JS, tem uma alteração sutil na linha 41.
      Esta alteração permite a criação de pastas para melhor divisão do
      dieretório SASS da arquitetura do TrayOpenCode

     / setby_percent.html: este file oferece recurso para exibir desconto em
      formato percentual [%] de produtos em promoção no display de produtos da
      loja. Exemplo: -20% de desconto.


##### resources
    / base: este diretorio conterá arquivos que mantém as paginas web 
     do TrayOpenCode dentro de um padrão de projeto do FrontEnd, permitindo, 
     ter reaproveitamento de código, soluções, funções entre outros

        base.scss => "constroe um padrão de formatação mais específico para 
                      controle do website"
        reset.scss => "formatação universal para ajustar, controlar e 
                       aplicar regras gerais"
        reuse.scss => "mixins e variables prontos para reuso durante formatação 
                       da folha de estilo"

    / forms: diretorio que oferece recursos gerais para formulários da loja
        /register
          register.scss => "formatação de reuso para pagina de cadastro na loja"
          register.js => "injeta elementos que permite usar placeholder e 
                          types [dos inputs] semânticos [do HTML5]"
   
    / helpers: diretorio que oferece helpers e objetos para as paginas.
        /product => "diretorio que determina a utlização de helpers 
                     relacionandos a pagina de produto [pages/product.html]"
           /snippet => "Pasta que contem snippets para serem instanciados"
              bundle.html => "[arquivo] snippet de `COMPRE JUNTO`, requer instancia
                              na pagina de produto [pages/product.html]"
           /product.html => "arquivo que contém uma miscelânea de helpers"