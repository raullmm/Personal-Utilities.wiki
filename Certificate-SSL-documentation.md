Welcome to the Personal-Utilities wiki!



# Generar y Verificar Certificados a partir de un Archivo PFX

## 1. Exportar el Certificado y la Clave Privada del PFX
El archivo PFX contiene el certificado, la clave privada, y los certificados intermedios. Para extraerlos:

### Extraer la Clave Privada:
```bash
openssl pkcs12 -in archivo.pfx -nocerts -nodes -out private.key
```
- `-in archivo.pfx`: El archivo PFX original.
- `-nocerts`: No incluye los certificados.
- `-nodes`: No cifra la clave privada.
- `-out private.key`: Guarda la clave privada como `private.key`.

### Extraer el Certificado Público:
```bash
openssl pkcs12 -in archivo.pfx -clcerts -nokeys -out certificate.crt
```
- `-clcerts`: Incluye solo el certificado público.
- `-nokeys`: No incluye la clave privada.
- `-out certificate.crt`: Guarda el certificado como `certificate.crt`.

### Extraer los Certificados Intermedios:
```bash
openssl pkcs12 -in archivo.pfx -cacerts -nokeys -out intermediates.crt
```
- `-cacerts`: Extrae solo los certificados intermedios.
- `-nokeys`: No incluye claves privadas.
- `-out intermediates.crt`: Guarda los intermedios como `intermediates.crt`.

---

## 2. Combinar el Certificado y los Intermedios en un Certificado Full Chain
El certificado full chain debe incluir tu certificado y los intermedios. Combínalos en un solo archivo:

```bash
cat certificate.crt intermediates.crt > fullchain.crt
```
Ahora tendrás el archivo `fullchain.crt`, que contiene tu certificado junto con los intermedios.

---

## Problema
El comando `openssl pkcs12` incluye metadatos adicionales (`Bag Attributes`) al extraer los certificados, que no son válidos en un archivo de cadena de certificados (`fullchain.crt`).

## Solución
Debemos procesar el archivo para eliminar los metadatos y asegurarnos de que solo queden las secciones del certificado (`-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----`).

### Pasos para corregir y generar un archivo `fullchain.crt`

### Extraer únicamente los certificados sin metadatos

Si los comandos anteriores agregaron los metadatos de las bolsas (`Bag Attributes`), puedes filtrarlos usando `awk` o un editor de texto. Aquí hay un ejemplo con `awk`:

```bash
awk '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/' intermediates.crt > intermediates_clean.crt
awk '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/' certificate.crt > certificate_clean.crt
```
Esto crea archivos `intermediates_clean.crt` y `certificate_clean.crt` sin los `Bag Attributes`.

### Combinar el certificado y los certificados intermedios

Junta ambos certificados en un archivo único que servirá como la cadena completa:

```bash
cat certificate_clean.crt intermediates_clean.crt > fullchain.crt
```

El archivo `fullchain.crt` ahora debe contener únicamente las secciones válidas del certificado.

---

## Verificar la validez del archivo `fullchain.crt`

Puedes validar el archivo resultante con OpenSSL para asegurarte de que no tiene problemas:

```bash
openssl x509 -in fullchain.crt -text -noout
```
Esto mostrará detalles sobre el certificado y confirmará que está correctamente formateado.

## Comprobar el emparejamiento entre el certificado y la clave privada

```bash
openssl x509 -noout -modulus -in fullchain.crt | openssl md5
openssl rsa -noout -modulus -in private.key | openssl md5
```

La salida de estos dos comandos tendrá que ser exactamente igual para asegurarnos de que no la clave con el certificado sean totalmente compatibles.