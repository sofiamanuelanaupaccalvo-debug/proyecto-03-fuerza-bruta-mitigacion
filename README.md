# Proyecto 03 — Ataque de fuerza bruta y mitigación

Laboratorio de seguridad donde se monta un servicio web vulnerable, se ataca con
fuerza bruta usando **Hydra** y luego se **mitiga** el ataque con *rate limiting*.
Todo en un entorno aislado, sin afectar servicios reales.

## 🎯 Objetivo
Demostrar cómo una contraseña débil puede ser comprometida por fuerza bruta y cómo
una medida simple de defensa (bloqueo por intentos) cambia por completo el resultado.

## 🧰 Herramientas y entorno
- **VirtualBox** con dos máquinas **Kali Linux**: una atacante y una víctima.
- Red **interna aislada** (la víctima usa un adaptador NAT solo para instalar librerías).
- Servidor web **Apache + PHP + MariaDB/MySQL** en la máquina víctima.
- **Hydra** (herramienta de fuerza bruta) y el diccionario **rockyou.txt**.

## 🔧 Desarrollo
1. Configuración de las dos máquinas y asignación de IPs fijas; verificación de
   conexión con `ping`.
2. Instalación de Apache, PHP y MariaDB en la víctima.
3. Creación de un usuario de base de datos con permisos limitados (solo acceso local).
4. Creación de una **aplicación de login simulada** (`login.php`) para las pruebas.
5. Instalación del módulo que permite a Apache ejecutar PHP.

## 💥 Ataque
- Descompresión del diccionario `rockyou.txt`.
- Ataque con **Hydra usando 16 hilos en paralelo**.
- La contraseña débil (`123456`) fue descubierta **en segundos**.

## 🛡️ Mitigación (rate limiting)
Se modificó `login.php` para que guarde, por cada IP, cuántos intentos fallidos hubo
y cuándo. Tras **3 intentos fallidos** se bloquea la IP durante **30 segundos**, antes
incluso de validar la contraseña.

| Escenario | Tiempo estimado del ataque |
|-----------|----------------------------|
| Sin protección | ~3 segundos |
| Con rate limiting | +75 horas |

El cuello de botella deja de ser la velocidad del atacante y pasa a ser la defensa
del servidor — el mismo principio que usan servicios reales.

## 📌 Detalle técnico
Durante las pruebas se detectó que usar "correcto"/"incorrecto" como respuesta daba
falsos positivos (la palabra "correcto" está dentro de "incorrecto"). Se corrigió con
claves que no se solapan: `ACCESO_CONCEDIDO`, `ACCESO_DENEGADO`, `CUENTA_BLOQUEADA`.

## ✅ Conclusiones
- Las contraseñas débiles son el punto de entrada más fácil.
- Una mitigación simple puede ser enormemente efectiva.
- La velocidad del atacante deja de importar cuando el servidor limita los intentos.

> ⚠️ Laboratorio realizado en un entorno 100% controlado y aislado, atacando únicamente
> un servicio propio creado con fines académicos. No se comprometió ningún servicio de terceros.
