---
type: concepto
status: activo
id: criptografia-de-clave-publica
titulo: "Criptografía de clave pública"
ingles: "Public-key cryptography"
tipo: concepto
area: "Matemáticas: álgebra, lógica y discreta"
nivel: intermedio
verificado: "Codex, 2026-12-05"
arriba: "[[Mapa - Matemáticas- álgebra, lógica y discreta|Mapa - Matemáticas: álgebra, lógica y discreta]]"
autores: ["Whitfield Diffie", "Martin E. Hellman", "Ronald L. Rivest", "Adi Shamir", "Leonard M. Adleman"]
obras: ["New Directions in Cryptography (1976)", "A Method for Obtaining Digital Signatures and Public-Key Cryptosystems (1978)"]
relacionados: ["numeros-primos", "teorema-fundamental-de-la-aritmetica", "aritmetica-modular", "grupos", "facturacion-electronica"]
sinonimos: ["cifrado asimetrico", "rsa", "firma digital", "diffie hellman", "clave publica y privada"]
fuentes: []
tags: [biblioteca, matematicas-algebra-logica-y-discreta]
---
# Criptografía de clave pública

## En una frase
Cifrado asimétrico con dos claves matemáticamente vinculadas: una pública para cifrar o verificar firmas y otra privada para descifrar o firmar.

## Explicación
Durante siglos, todo cifrado fue simétrico: emisor y receptor necesitaban acordar de antemano una misma clave secreta por un canal seguro. En 1976, Whitfield Diffie y Martin Hellman resolvieron ese cuello de botella proponiendo la criptografía asimétrica o de clave pública, materializada en 1978 por Ronald Rivest, Adi Shamir y Leonard Adleman con el algoritmo RSA. El sistema se basa en funciones trampa unidireccionales: operaciones fáciles de calcular en un sentido (como multiplicar dos números primos gigantescos o exponenciar en aritmética modular y curvas elípticas), pero computacionalmente inviables de deshacer sin un dato secreto. Cada usuario difunde abiertamente su clave pública y resguarda su clave privada: cualquiera cifra mensajes con la clave pública que solo la clave privada puede abrir, y al aplicar la clave privada sobre un resumen del documento se genera una firma digital verificable por terceros.

## Ejemplo
En un RSA miniatura con p = 3 y q = 11, tenemos n = 33 y (3-1)*(11-1) = 20. Con clave pública e = 7 y privada d = 3 (7*3 = 21 ≡ 1 mod 20), el mensaje m = 2 se cifra como 2^7 = 128 ≡ 29 (mod 33) y se descifra como 29^3 = 24.389 ≡ 2 (mod 33).

## Para su negocio
Habilita la facturación electrónica con firma digital, las transferencias bancarias seguras, los certificados HTTPS de tiendas en línea y las conexiones VPN corporativas. Comprender la diferencia entre clave pública y privada evita vulnerabilidades graves en la custodia de credenciales digitales de la empresa.

## Referencias
- Autor: Whitfield Diffie
- Autor: Martin E. Hellman
- Autor: Ronald L. Rivest
- Autor: Adi Shamir
- Autor: Leonard M. Adleman
- Obra: New Directions in Cryptography (1976)
- Obra: A Method for Obtaining Digital Signatures and Public-Key Cryptosystems (1978)

## Relacionados
[[Números primos]] · [[Teorema fundamental de la aritmética]] · [[Aritmética modular]] · [[Grupos]] · [[Facturación electrónica en Bolivia]]
