# laravel-idempotency

Pacote Laravel para tornar endpoints seguros contra retentativas usando o header `Idempotency-Key`.

> Status: em desenvolvimento. O roadmap está nas [issues](../../issues).

## Objetivo

Se o cliente repetir a mesma requisição com a mesma chave, a resposta original é devolvida sem executar a ação de novo. Requisições concorrentes com a mesma chave são serializadas ou rejeitadas com `409`.

## Uso (planejado)

```php
Route::post('/charges', ChargeController::class)->middleware('idempotent');
```

```php
#[Idempotent(ttl: 86400)]
public function store(Request $request) { /* ... */ }
```

## Recursos planejados

- Middleware com fingerprint do request (rejeita mesma chave com corpo diferente)
- Drivers de armazenamento: cache e banco de dados
- Lock para requisições concorrentes
- Replay de status, headers e corpo, com header `Idempotent-Replayed: true`
- Configuração publicável
- Testes com Pest e matriz de CI para as versões de PHP e Laravel suportadas

## Instalação

```bash
composer require moreiraandre/laravel-idempotency
```

(disponível após a primeira release no Packagist)

## Licença

MIT
