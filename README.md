# graphql-ruby + devise + Single Page Application on Rails

## Includes

- Ruby on Rails
- graphql-ruby
- Devise authentication
- Single Page Application

## Install

```
docker-compose build
docker-compose run --rm app yarn
docker-compose run --rm app bin/setup
```

## Server start

```
make up
```

or 

```
make up-verbose
```

## Graphql types generate

```
make generate
```

## Database

```
make migrate
make seed
```

see Makefile

## Test

```
make test
make test-all
make jest
```

## Generate component

```
make new-component
```
