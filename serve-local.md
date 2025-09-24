# Cómo ejecutar localmente

## Métodos recomendados:

### 1. Python (Más común)
```bash
cd dist
python3 -m http.server 8000
```
Visita: http://localhost:8000

### 2. Node.js
```bash
cd dist
npx serve .
```
Visita: http://localhost:3000

### 3. PHP
```bash
cd dist
php -S localhost:8000
```
Visita: http://localhost:8000

## ¿Por qué no funciona abrir index.html directamente?
- Los navegadores bloquean scripts por seguridad (CORS)
- Los archivos PHP no se ejecutan
- Las APIs externas fallan
- Necesitas un servidor web real
