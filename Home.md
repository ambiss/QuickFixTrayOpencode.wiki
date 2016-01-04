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
        reuse.scss => "mixins e variables prontas para reuso na durante formatação 
                       da folha de estilo"

    / forms: diretorio que oferecer recursos gerais para formulários do TrayOpenCode
        /register
          register.scss => "formatação de reuso para pagina de cadastro na loja"
          register.js => "injeta elementos que permite usar placeholder e 
                          types semânticos [HTML5]"
