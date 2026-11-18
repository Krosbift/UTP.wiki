# ⭐ Proyectos destacados

Los proyectos más completos del repositorio, con un poco más de contexto que en los README.

---

## 🔤 GOX Compiler
**Compiladores (IS753)** · Python · [ver proyecto](https://github.com/Krosbift/UTP/tree/main/IS753-Compiladores/GOX-Compiler)

Compilador completo para GOX, un lenguaje imperativo con variables, funciones, ciclos, acceso a memoria y tipos `int`, `float`, `char` y `bool`.

```mermaid
flowchart LR
    SRC["📄 .gox"] --> LEX["Lexer"] --> PAR["Parser"] --> CHK["Checker"] --> IR["IR"] --> VM["Stack Machine"]
```

**Lo más interesante:** puede ejecutar programas que dibujan el conjunto de Mandelbrot en consola.

---

## 🖥️ Computador RISC‑V
**Arquitectura de Computadores (IS614)** · SystemVerilog · [ver proyecto](https://github.com/Krosbift/UTP/tree/main/IS614-ArquitecturaDeComputadores/ProyectoFinal-Computador)

Procesador RISC‑V de 5 etapas (IF, ID, EX, MEM, WB) con unidad de forwarding y detección de riesgos *load‑use*, conectado a un teclado PS/2 y a un monitor VGA.

**Lo más interesante:** todo el computador, del procesador a los periféricos, está descrito en hardware y corre sobre una FPGA real.

---

## 🏦 gRPC Bank
**Sistemas Distribuidos (IS983)** · Java + Angular · [ver proyecto](https://github.com/Krosbift/UTP/tree/main/IS983-SistemasDistribuidos/grpc-bank)

Banco con usuarios, cuentas y transacciones. El cliente web habla con el servidor mediante gRPC‑Web a través de un proxy.

**Lo más interesante:** el saldo total del banco y las transacciones llegan en *server streaming*, sin recargar la página.

---

## 🛒 Alkosto
**Ingeniería de Software I (IS714)** · Angular + NestJS · [ver proyecto](https://github.com/Krosbift/UTP/tree/main/IS714-IngenieriaDeSoftware-I/alkosto)

E‑commerce hecho en equipo, con catálogo, búsqueda en vivo, carrito y verificación por correo, SMS y WhatsApp.

**Lo más interesante:** incluye pruebas de carga con k6 y JMeter que simulan a un usuario escribiendo en el buscador.

---

## ♟️ Ajedrez gráfico
**Programación I (IS105)** · Racket · [ver proyecto](https://github.com/Krosbift/UTP/tree/main/IS105-Programacion-I/ProyectoFinal-AjedrezGrafico)

El proyecto final del primer semestre: ajedrez para dos jugadores con interfaz gráfica, jaque, jaque mate y coronación.

**Lo más interesante:** es el punto de partida de todo el recorrido.
