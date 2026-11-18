# 🛠️ Guía de instalación

Qué necesitas instalar para ejecutar cada proyecto. No hace falta instalarlo todo: busca la asignatura que te interesa.

| Asignatura | Herramientas |
| :--- | :--- |
| IS105 · Programación I | Racket |
| IS284 · Programación II | GCC (MinGW en Windows) · SDL2 para el proyecto final |
| IS304 · Estructura de Datos | G++ con C++17 |
| IS453 · Programación III | MiniZinc · SWI‑Prolog |
| IS553 · Programación IV | JDK 22 · Maven · SQL Server |
| IS614 · Arquitectura de Computadores | Intel Quartus Prime · tarjeta FPGA |
| IS623 · Computación Gráfica | Python 3 · pip |
| IS634 · Electrónica Digital | Intel Quartus Prime · ModelSim/Questa |
| IS714 · Ingeniería de Software I | Node.js · PostgreSQL · k6 / JMeter (opcional) |
| IS734 · Sistemas Operativos | Node.js |
| IS753 · Compiladores | Python 3 (Miniconda opcional) |
| IS983 · Sistemas Distribuidos | JDK · Maven · Node.js · PostgreSQL · Envoy o grpcwebproxy |

---

## 🧩 Racket
1. Descarga Racket desde <https://racket-lang.org/download/> (incluye **DrRacket**).
2. Abre el archivo `.rkt` y presiona **Run**.

## ⚙️ C y C++
- **Windows:** instala [MSYS2](https://www.msys2.org/) y luego `pacman -S mingw-w64-ucrt-x86_64-gcc`.
- **Linux:** `sudo apt install build-essential`.
- **macOS:** `xcode-select --install`.

```bash
gcc archivo.c -o programa        # C
g++ -std=c++17 main.cpp -o main  # C++
```

## 🧠 MiniZinc y Prolog
- [MiniZinc IDE](https://www.minizinc.org/software.html): abre el `.mzn` y presiona **Run**.
- [SWI‑Prolog](https://www.swi-prolog.org/download/stable): `swipl archivo.pl`.
- Los notebooks `.swinb` se abren en [SWISH](https://swish.swi-prolog.org/).

## ☕ Java y Maven
1. Instala un JDK (por ejemplo [Eclipse Temurin](https://adoptium.net/)).
2. Los proyectos traen *Maven Wrapper*, así que basta con `./mvnw spring-boot:run`.

## 🐍 Python
```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Linux / macOS
pip install -r requirements.txt
```

## 🟩 Node.js
Instala la versión LTS desde <https://nodejs.org/> y en cada proyecto ejecuta:

```bash
npm install
npm start      # o npm run dev
```

## 🖥️ Quartus y FPGA
1. Descarga **Intel Quartus Prime Lite** (gratuito) desde el sitio de Intel.
2. Crea un proyecto, agrega los `.sv` y define el módulo tope indicado en el README del proyecto.
3. Asigna los pines según tu tarjeta y programa la FPGA.

## 🐘 Bases de datos
Los proyectos que usan base de datos leen las credenciales de **variables de entorno** o de un archivo `.env`. Ningún proyecto incluye contraseñas reales: crea tu propia base de datos local (PostgreSQL o SQL Server) y configura las variables indicadas en cada README.
