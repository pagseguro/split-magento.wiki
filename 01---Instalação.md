# Instalação

## Antes de iniciar

É recomendável que faça um backup completo de sua loja e banco de dados antes de iniciar.

## Métodos de instalação

O método recomendado é via Composer, no entanto, caso queira, também é possível fazer uma instalação com upload manual ou ainda via Git clone.

### Via Composer

Na pasta do projeto execute:

```ssh
composer require pagbank/split-magento
```

Após a instalação pelo Composer, execute os seguintes comandos:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```

### Via Upload de arquivos

1. Na raiz de seu site, crie a pasta:

```sh
app/code/PagBank/SplitMagento
```

2. Faça o download de acordo com a versão usada:

- [Magento 2.4.6+](https://github.com/pagbank/split-magento/archive/refs/heads/Magento@2.4.6.zip)
- [Magento 2.4.0 até Magento 2.4.5](https://github.com/pagbank/split-magento/archive/refs/heads/Magento@2.4.0-2.4.5.zip)
- [Magento 2.3.x](https://github.com/pagbank/split-magento/archive/refs/heads/Magento@2.3.zip) 

Descompacte o arquivo recebido.

3. Envie o conteúdo da pasta obtida no download para dentro da pasta PaymentMagento que você criou em app/code/PagBank/SplitMagento.

4. Para registrar o módulo, execute os seguintes comandos na pasta principal do Magento:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```

### Via Git

1. Clone o repositório:

#### Por ssh

```sh
git clone git@github.com:pagbank/split-magento.git app/code/PagBank/SplitMagento
```

#### Por http

```sh
git clone https://github.com/pagbank/split-magento.git app/code/PagBank/SplitMagento
```

2. Para registrar o módulo, execute os seguintes comandos:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```
