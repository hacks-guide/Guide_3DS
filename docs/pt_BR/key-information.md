# Informação Importante

::: info

Se esta for a sua primeira vez aplicando mods em um 3DS (ou se você não for familiarizado com tecnologia), continue lendo! Caso contrário, se você possuir experiência prévia e souber o que está fazendo, vá para [Começando](get-started).

:::

Esta página cobre algumas terminologias básicas de computador e informações específicas do 3DS que você deve saber antes de seguir este guia.

Cada seção é recolhida por padrão. Clique ou toque no nome da seção para abri-la.

## Compatibilidade

:::: details Com quais consoles este guia é compatível?

::: info

![](/images/screenshots/onboarding/compatible.png)

:::

Este guia funciona com todos os consoles de varejo da família de consoles do Nintendo 3DS (incluindo o 3DS, 3DS XL/LL, 2DS, New 3DS, New 3DS XL/LL e New 2DS XL/LL), independentemente da região ou firmware. NÃO é compatível com a família de consoles DSi (DSi, DSi XL/L). Para consoles da família DSi, consulte [este guia](https://dsi.cfw.guide) em vez disso.

::::

:::: details Que tipo de computador / hardware preciso ter para seguir este guia?

::: info

![](/images/screenshots/onboarding/os.jpg)

:::

Na maioria dos casos você pode seguir este guia desde que você consiga baixar arquivos da internet e copiá-los para seu cartão SD. This includes most consumer electronic devices, such as computers running Windows, macOS, Linux (including SteamOS), and ChromeOS (Chromebooks), as well as phones and tablets running Android and iOS. Dependendo do seu dispositivo eletrônico, talvez seja necessário comprar um adaptador de cartão SD para permitir que ele leia seu cartão SD.

::::

:::: details Que tipo de cartão SD meu console usa/precisa?

::: info

![](/images/screenshots/onboarding/sdcard.jpg)

:::

O local de inserção do cartão SD e tipo de cartão SD aceito dependem do modelo de seu 3DS. Mais informações podem ser encontradas na [página oficial de suporte da Nintendo](https://en-americas-support.nintendo.com/app/answers/detail/a_id/271/~/how-to-insert-an-sd-card-or-microsd-card). Note que em consoles de New 3DS e New 3DS XL, você precisará de uma chave de fenda (JIS 00) para acessar o cartão microSD, localizado sob a placa de fundo.

Seu cartão (micro)SD deve estar de acordo com os seguintes requisitos:

- **Brand**: Any name brand (Samsung, Kingston, Lexar, etc.)
  - Cuidado com cartões SD falsos ou ilegítimos (por exemplo, Memory SD, PRO PLUS, SanDian, Extreme Pro), particularmente aqueles comprados de mercados online como AliExpress. Veja [aqui](https://www.flashcarts.net/microsd-fakes) um guia sobre como identificar cartões SD falsos. Usar um cartão SD falso ou ilegítimo muito provavelmente resultará em coisas que não funcionam, ou até mesmo em **perda de dados**!
  - **SanDisk** SD cards are currently not recommended for new purchases due to ongoing quality concerns, but are still preferable to fake SD cards.
- **Capacidade**: entre 2GB e 128GB (inclusivo)
  - Estes cartões serão rotulados como SD (<=2GB), SDHC (4GB-32GB) ou SDXC (64GB+)
  - Cartões menores que 2GB são insuficientes devido ao tamanho mínimo de um dump da NAND (cerca de 1GB), que é feito no final deste guia como uma medida de segurança
  - Cartões de 200GB ou maiores ainda funcionarão, mas não são recomendados devido a possíveis problemas com gráficos em DS/GBA e temas personalizados
- **Velocidade**: Qualquer
  - Currently, the cheapest cards on the market are **Class 10** (e.g. Samsung Evo). Cartões mais rápidos são aceitáveis, mas o 3DS não pode aproveitar suas velocidades
- **Formato**: FAT32 com MBR
  - Cards that are 32GB or smaller should already be formatted in this way, while larger SD cards will have to be manually formatted: [Windows](formatting-sd-(windows)), [macOS](formatting-sd-(mac)), [Linux](formatting-sd-(linux)), [Linux (KDE)](formatting-sd-(kde))

Para consoles que usam um cartão SD de tamanho comum, um cartão microSD em um adaptador de cartão SD funcionará de forma idêntica.

::: info

É altamente recomendado que **use apenas um cartão SD** com um console em determinado momento, já que você não pode unir os conteúdos de dois cartões SD mais tarde. Então, se o seu console já possui um cartão SD, você deve usar esse cartão SD para aplicar mods em seu console, ou copie tudo para um cartão SD maior antes ou depois de realizar os mods.

:::

::: info

Se você quiser, você pode verificar se há erros no seu cartão SD antes de seguir este guia usando [H2testw](h2testw-(windows))/[ValiDrive](https://www.grc.com/validrive.htm) (Windows), [F3 (Linux)](f3-(linux)), ou [F3XSwift (Mac)](f3xswift-(mac)).

:::

::::

:::: warning

:::details Riscos em potencial (Aviso)

Ao modificar seu console, você o sujeita a possibilidade remota (mas não zero) de que o console possa ter um brick (renderizado como não-funcional). _**Colocar arquivos em locais incorretos NÃO irá causar um brick em seu console**_, mas pular as instruções de forma proposital talvez o faça.

Resumindo: Aplicar mods seu console é seguro, mas é _**sua responsabilidade**_ se algo der errado.

:::

::::

## Terminologia importante

::: warning

Apenas seguir este guia não deve resultar em perda de dados, mas a corrupção do cartão SD é sempre uma possibilidade. Você deve fazer um backup do seu cartão SD (especialmente da pasta `Nintendo 3DS`) se você possuir dados importantes.

:::

:::: details O que "raíz do SD" ou "/luma/" significam?

::: info

![](/images/screenshots/onboarding/sdroot.png)

:::

Ao copiar arquivos para o cartão SD, é importante copiá-los para o local correto - caso contrário o console não detectará o arquivo e o exploit ou software que você estiver tentando utilizar não funcionará. Um termo que você verá frequentemente neste guia é **raíz do cartão SD**, que significa que você não está dentro de nenhuma pasta no seu cartão SD. O diretório que aparece quando você abre seu cartão SD pela primeira vez no computador é chamado de 'raíz'.

Você também poderá ver nomes de pastas indicados assim: `/pasta/`. As barras são usadas para indicar diretórios e não fazem parte do nome da pasta. Por exemplo, `/pasta1/pasta2/` se refere à `pasta2` dentro da `pasta1`:

::: info

![](/images/screenshots/onboarding/folders.png)

:::

**Sinais de Maior Que e Menor Que** (\< e \>) também são usados ocasionalmente para se referir a identificadores específicos do sistema. Por exemplo, se o guia diz `<ID0>`, ele está se referindo ao identificador específico do sistema dentro da pasta `Nintendo 3DS` e não uma pasta literalmente chamada "ID0":

::: info

![](/images/screenshots/onboarding/anglebrackets.png)

:::

::::

:::: details Como baixo arquivos do GitHub?

::: info

![](/images/screenshots/onboarding/github.png)

:::

Neste guia, você copiará os arquivos baixados no seu computador/telefone para o cartão SD do seu console. Vários destes arquivos vêm do GitHub, que é um site utilizado por desenvolvedores para publicar seus trabalhos de código aberto. Ao baixar arquivos do GitHub, você deverá baixar o arquivo que _não_ é o código-fonte.

::::

:::: details Como eu extraio/abro um arquivo ZIP?

::: info

![](/images/screenshots/onboarding/zipfiles.png)

:::

Alguns dos arquivos que você deverá baixar vêm no formato de arquivo `.zip`, utilizado para comprimir vários arquivos em um único arquivo.

Quando dizem para "copiar (arquivo) de (arquivo).zip" significa que você precisa abrir (ou "extrair") o arquivo ZIP. Dentro do arquivo ZIP estará o arquivo que você precisará e poderá copiá-lo para o local especificado do seu cartão SD.

Na maioria dos sistemas operacionais, você pode extrair arquivos clicando duas vezes no arquivo. Se isso não funcionar, você pode instalar uma ferramenta de extração confiável de terceiros como o [7-zip](https://7-zip.org/).

::: warning

O aplicativo para Windows "WinRAR" é conhecido especificamente por causar problemas de compatibilidade com o 3DS, particularmente com a instalação de custom firmware. Se estiver em um computador com Windows, use o Gerenciador de Arquivos padrão ou o 7-zip para extrair arquivos.

:::

::::

:::: details O que são extensões de arquivos?

::: info

![](/images/screenshots/onboarding/fileext.png)

:::

Se seu computador for Windows, as extensões do arquivo podem estar ocultas por padrão, o que pode dificultar para achar os arquivos. Para exibir as extensões de arquivos, siga [estas instruções](file-extensions-(windows)).

::::

:::: details O que significa "ejetar" um cartão SD?

::: info

![](/images/screenshots/onboarding/eject-windows.png)

:::

Na maioria dos dispositivos, seu gerenciador de arquivos terá um botão de Ejetar (⏏️) para o seu cartão SD. A utilização dessa opção interrompe todas as atividades com segurança e desmonta o cartão para que possa ser removido.

Isto é **muito** importante porque remover o cartão SD enquanto ele estiver em uso pode causar corrupção e afetar negativamente o resultado de exploits ao aplicar mods em seu 3DS.

::::

## Obtendo ajuda

Se você experienciar algum problema enquanto segue este guia, existem muitas maneiras de obter ajuda!

- Se você possuir qualquer dúvida não respondida nesta página, as respostas podem estar no [FAQ de Pré-Instalação](faq#pre-installation-faq).
- Se você estiver experienciando um problema ao seguir este guia, você pode verificar a página de [Troubleshooting](troubleshooting).
- Se os recursos que fornecemos aqui não forem úteis, você pode obter suporte individual em [Nintendo Homebrew no Discord](https://discord.gg/MWxPgEp).

::: tip

Continue em [Começando](get-started)

:::
