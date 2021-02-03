# Tester la config CircleCI en local

Installer la CLI: https://circleci.com/docs/2.0/local-cli-getting-started/#section=getting-started

Build et Run:
> A partir de la version 2.1, il y'a une étape supplémentaire de build
```
circleci config process .circleci/config.yml > process.yml
circleci local execute -c process.yml --job build
```

> Note: le cache ne fonctionne pas en local