# Short guide how to generate documentation

## Prerequisites

### phpDocumentator

Install phpDocumentator with PEAR.

```sh
pear channel-discover pear.phpdoc.org
pear install phpdoc/phpDocumentor
```

Source: [https://phpdoc.org/](https://phpdoc.org/)

### Generate documentation from a command line

```sh
/usr/bin/php /usr/bin/phpdoc -d $ProjectFileDir$/src/ -t $ProjectFileDir$/phpdocs/docs
```

A complete example

```sh
/usr/bin/php /usr/bin/phpdoc -d /home/radoslavc/PhpstormProjects/kontent-delivery-sdk-php/src/ -t /home/radoslavc/PhpstormProjects/kontent-delivery-sdk-php/phpdocs/docs
```

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/kontent-delivery-sdk-php/wiki/Generate-documentation-manually?pixel)
