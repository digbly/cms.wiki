## Core function
### Get client ip (Support cloudflare dns)
```
$ip = get_client_ip();
```
### Get database config
```
$config = get_config($key, $default = null);
```
Params:
- string $key : Config key in database (E.x: `title`)
- mixed $default : Default value if result empty

