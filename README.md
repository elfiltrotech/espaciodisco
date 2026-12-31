# espaciodisco

**¿Se te llenó el disco y no sabes qué lo ocupa?** Esta herramienta de terminal te lo enseña de un vistazo.

`espaciodisco` mira una carpeta y lista lo que hay dentro (subcarpetas y archivos sueltos) **de mayor a menor**, con una **barra de colores**, el **tamaño** y el **porcentaje** del total. Si quieres ir más al detalle, `--archivos` te muestra los archivos más grandes que hay dentro, en cualquier nivel.

No borra nada. Solo mira y te lo cuenta.

![Qué ocupa espacio en la carpeta personal](capturas/02-carpeta-personal.png)

En la captura de arriba, la carpeta personal ocupa **951,7 MB** en **3007 archivos**. Casi todo está en `.rustup/` (581,0 MB, el 61,1 %). Así se ve enseguida por dónde empezar a mirar.

---

## Índice

1. [Qué problema resuelve](#qué-problema-resuelve)
2. [Qué es Blood](#qué-es-blood)
3. [Antes de empezar: palabras que vas a ver](#antes-de-empezar-palabras-que-vas-a-ver)
4. [Instalación paso a paso (Linux)](#instalación-paso-a-paso-linux)
5. [Cómo usarlo](#cómo-usarlo)
6. [Cómo leer el resultado](#cómo-leer-el-resultado)
7. [Cómo cuenta el tamaño](#cómo-cuenta-el-tamaño)
8. [Cómo se comprobó que los números son correctos](#cómo-se-comprobó-que-los-números-son-correctos)
9. [Seguridad](#seguridad)
10. [Limitaciones](#limitaciones)
11. [Preguntas frecuentes](#preguntas-frecuentes)
12. [Para quien quiera leer el código](#para-quien-quiera-leer-el-código)
13. [Licencia](#licencia)

---

## Qué problema resuelve

Cuando el disco se llena, el ordenador se pone lento, no puedes guardar fotos y a veces ni siquiera puedes actualizar el sistema. El mensaje suele ser vago: *«no hay espacio»*. Lo difícil es saber **qué carpeta** o **qué archivo** se está comiendo el disco.

`espaciodisco` responde a esa pregunta. Tú le dices una carpeta (por ejemplo, tu carpeta personal) y él te devuelve una lista ordenada: primero lo que más ocupa, con una barra para comparar de un vistazo.

Después puedes entrar en la carpeta más grande y repetir, como quien abre cajas dentro de cajas, hasta encontrar el archivo o la carpeta culpable.

---

## Qué es Blood

**Blood** es un lenguaje de programación nuevo, creado por Anomaly. Sirve para escribir programas como este. Está en **pre-alpha**: todavía cambia mucho y, antes de la versión 1.0, esos cambios no son compatibles con lo anterior. Este proyecto se compiló con **Blood 0.0.28**.

Un lenguaje de programación es el idioma en el que se escribe el código. El código de `espaciodisco` está en el archivo `main.blood`. Para convertirlo en un programa que puedas ejecutar, hace falta el compilador de Blood (el programa llamado `blood`) y, en Linux, también **Clang** (otro compilador que Blood usa por debajo).

Sitio oficial: [https://blood-lang.org](https://blood-lang.org)  
Código de Blood: [https://github.com/anomalyco/blood](https://github.com/anomalyco/blood)

---

## Antes de empezar: palabras que vas a ver

Si nunca has usado la terminal, esta tabla te basta para seguir la guía.

| Palabra | Qué significa, en sencillo |
|---|---|
| **Terminal** | Una ventana donde escribes órdenes y pulsas Intro. El ordenador las ejecuta y te responde con texto. |
| **Comando** | Una orden que escribes en la terminal, por ejemplo `ls` (listar archivos). |
| **Carpeta** | Un cajón donde se guardan archivos y otras carpetas. También se llama *directorio*. |
| **Ruta** | La dirección de un archivo o carpeta, por ejemplo `/home/ana/Fotos`. |
| **Carpeta personal** | Tu carpeta de usuario. En Linux suele ser `/home/tu-nombre`. El atajo `~` significa «mi carpeta personal». |
| **Compilar** | Traducir el código (`main.blood`) a un programa que el ordenador puede ejecutar (`./espaciodisco`). |
| **Opción** | Un extra que pones detrás del nombre del programa, por ejemplo `-n 6` para ver solo 6 filas. |

En esta guía, las líneas que empiezan por `$` son ejemplos. Tú **no** escribes el `$`: escribes lo que viene después y pulsas Intro.

---

## Instalación paso a paso (Linux)

Esta herramienta se ha **probado solo en Linux**. Blood en Windows todavía es experimental (más abajo hay una nota).

Vas a hacer seis cosas, en este orden:

1. Abrir una terminal.
2. Instalar Clang 16 o más nuevo.
3. Instalar Blood.
4. Decirle al sistema dónde está Blood (el PATH).
5. Descargar este proyecto.
6. Compilarlo.

### 1. Abre una terminal

- En Ubuntu y muchas distribuciones: pulsa `Ctrl + Alt + T`, o busca «Terminal» en el menú de aplicaciones.
- Verás una ventana con un cursor parpadeando. Ahí escribes los comandos.

### 2. Instala Clang 16 o más nuevo

Blood en Linux necesita **Clang 16+** (la versión 16 o una posterior).

En Ubuntu o Debian:

```sh
sudo apt update
sudo apt install clang
```

`sudo` pide tu contraseña de usuario. Mientras escribes la contraseña **no se ven asteriscos**: es normal. Pulsa Intro al terminar.

Comprueba que Clang está instalado:

```sh
clang --version
```

Deberías ver un número de versión. Si es 16 o mayor, puedes seguir. Si tu distribución es otra (Fedora, Arch, etc.), instala Clang con el gestor de paquetes de esa distribución y vuelve a comprobar la versión.

### 3. Instala Blood con el instalador oficial

Copia este comando, pégalo en la terminal y pulsa Intro:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
```

El instalador descarga Blood, comprueba que el archivo es el auténtico y lo deja en tu carpeta personal, dentro de `~/.blood`. No hace falta ser administrador para este paso.

Cuando termine, el instalador te recuerda que añadas Blood al PATH (el siguiente paso).

### 4. Añade Blood al PATH

El **PATH** es la lista de sitios donde la terminal busca los programas. Si Blood no está en esa lista, al escribir `blood` verás un error del tipo «orden no encontrada».

Para la terminal que tienes abierta ahora:

```sh
export PATH="$HOME/.blood/bin:$PATH"
```

Para que siga funcionando **la próxima vez** que abras una terminal, añade esa misma línea al final de tu archivo de configuración. En Ubuntu, con bash, suele ser `~/.bashrc`:

```sh
echo 'export PATH="$HOME/.blood/bin:$PATH"' >> ~/.bashrc
```

Cierra la terminal, ábrela otra vez y comprueba:

```sh
blood --version
```

Deberías ver algo parecido a `blood 0.0.28`. El número puede ser más nuevo: Blood está en pre-alpha y publica versiones a menudo. Este proyecto se escribió y se probó con **0.0.28**.

### 5. Descarga este proyecto

Necesitas `git` (la herramienta que clona repositorios). Si no lo tienes, en Ubuntu o Debian:

```sh
sudo apt install git
```

Luego:

```sh
git clone https://github.com/elfiltrotech/espaciodisco.git
cd espaciodisco
```

`git clone` copia el proyecto a una carpeta llamada `espaciodisco`. `cd espaciodisco` entra en esa carpeta. A partir de aquí, los comandos se ejecutan **dentro** de esa carpeta.

Si no quieres usar `git`, también puedes descargar el ZIP desde la página de GitHub del proyecto, descomprimirlo y entrar en la carpeta con `cd`.

### 6. Compila en modo release

Dentro de la carpeta del proyecto:

```sh
blood build --release
```

`--release` pide una versión optimizada, más rápida al ejecutarse. Si todo va bien, verás un mensaje de que se ha generado `espaciodisco`.

![Compilar espaciodisco con Blood](capturas/01-compilar.png)

Comprueba que el programa existe:

```sh
ls -lh espaciodisco
```

Y pruébalo con tu carpeta personal:

```sh
./espaciodisco ~
```

El `./` delante significa «este programa, el que está en esta carpeta». Sin `./`, la terminal buscaría `espaciodisco` en el PATH y no lo encontraría.

El archivo `espaciodisco` (el programa ya compilado) **no** se guarda en GitHub. Cada persona lo genera en su ordenador con `blood build --release`.

---

## Cómo usarlo

Forma general:

```sh
./espaciodisco [opciones] [carpeta]
```

Si no indicas carpeta, se analiza la carpeta en la que estás ahora (`.`).

### Ejemplos reales

```sh
./espaciodisco ~               # qué ocupa espacio en tu carpeta personal
./espaciodisco ~/.rustup       # entra en una subcarpeta para ver el detalle
./espaciodisco -a -n 6 ~       # los 6 archivos más grandes dentro de ~
./espaciodisco --ayuda         # muestra la ayuda
```

### Todas las opciones

| Opción | Qué hace |
|---|---|
| `-n, --top N` | Cuántas filas mostrar. Por defecto son **10**. |
| `-a, --archivos` | En vez de subcarpetas, lista los **archivos más grandes** que hay dentro, en cualquier nivel. |
| `--color` | Usa colores aunque la salida no sea una terminal (por ejemplo, si guardas el resultado en un archivo). |
| `--sin-color` | Nunca usa colores. Las barras se dibujan con `█` y `░`. |
| `-h, --ayuda` | Muestra la ayuda. |

Los colores **se activan solos** cuando la salida es una terminal. Si rediriges el resultado a un archivo, se apagan, salvo que pongas `--color`.

Puedes combinar opciones. Por ejemplo, `-a -n 6 ~` significa: «en mi carpeta personal, muéstrame los 6 archivos más grandes».

### Otras capturas

Entrar en `.rustup` para ver el detalle, y listar los 6 archivos más grandes de la carpeta personal:

![Detalle de .rustup y los archivos más grandes](capturas/03-detalle-rustup-archivos.png)

La misma idea aplicada a `/usr` (programas y bibliotecas del sistema):

![Qué ocupa espacio en /usr](capturas/05-usr-y-du.png)

---

## Cómo leer el resultado

Un resultado típico se parece a esto (aquí sin colores, para que se lea bien en cualquier sitio):

```
▌ ¿Qué ocupa espacio en /home/box
  951,7 MB en 3007 archivos

  .rustup/     ██████████████████████████████████    581,0 MB   61,1 %
  .blood/      ████████████████░░░░░░░░░░░░░░░░░░    271,5 MB   28,5 %
  .cache/      ████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░     61,0 MB    6,4 %
```

Cada parte significa esto:

| Parte | Qué te dice |
|---|---|
| **Título** | Qué carpeta se ha analizado. |
| **Línea del total** | Cuánto ocupan, juntos, los archivos de esa carpeta, y cuántos archivos hay. En el ejemplo: 951,7 MB en 3007 archivos. |
| **Nombre** | Una subcarpeta (termina en `/`) o un archivo suelto. |
| **Barra** | Compara esa fila con la **más grande** de la lista. La primera barra está llena del todo. Las demás son más cortas si ocupan menos que la primera. |
| **Tamaño** | Lo que ocupa esa fila, en unidades fáciles de leer (B, KB, MB, GB, TB). |
| **Porcentaje** | Qué parte del **total de la carpeta** representa esa fila. En el ejemplo, `.rustup/` es el 61,1 % de los 951,7 MB. |

Detalles útiles:

- Las unidades son **binarias**: 1 KB = 1024 B, 1 MB = 1024 KB, igual que `du -h`. Por eso a veces verás números un poco distintos de los que anuncia el fabricante del disco (ellos suelen usar 1 KB = 1000 B).
- Un porcentaje **0,0 %** no significa que el archivo esté vacío. Significa que es muy pequeño comparado con el total. El tamaño de al lado (por ejemplo `55,8 KB`) sigue siendo el dato exacto redondeado.
- Si hay más elementos de los que caben en las filas pedidas, al final aparece una línea como `… y 7 elementos más: 1,3 KB`.
- Si alguna carpeta no se pudo leer, aparece un aviso del tipo `(N elementos no se pudieron leer y no se cuentan)`.
- Con `--archivos`, las rutas largas se acortan conservando la **primera carpeta** y el **nombre del archivo**, por ejemplo `.rustup/…/libLLVM.so.23.1-rust-1.101.0-stable`.

La barra y el porcentaje **no miden lo mismo**:

- La **barra** compara cada fila con la más grande de la lista (la primera).
- El **porcentaje** compara cada fila con el total de toda la carpeta.

---

## Cómo cuenta el tamaño

- Suma el tamaño real de los **archivos normales** (lo que ocupa el contenido), recorriendo las subcarpetas.
- **No sigue enlaces simbólicos** (atajos) y no cuenta los propios enlaces, para no contar nada dos veces.
- Si alguna carpeta no se puede leer (por permisos), la omite y avisa cuántos elementos quedaron fuera.
- Por eso los números coinciden con `find <carpeta> -type f` sumando tamaños, y pueden diferir un poco de `du`, que además cuenta el tamaño de las carpetas y de los enlaces simbólicos, y cuenta una sola vez los archivos con enlaces duros.
- Las unidades son binarias (1 KB = 1024 B), igual que `du -h`.

---

## Cómo se comprobó que los números son correctos

Pruebas hechas en **Linux**, con **Blood 0.0.28**:

- Carpeta personal `/home/box`: el total coincide exactamente con `find` (mismo número de bytes y de archivos).
- `/usr`: **55.752 archivos** y **4.442.225.515 bytes**, igual que `find`.

Comparación con `du` en la carpeta personal (los números de `du` pueden diferir un poco, por lo explicado arriba):

![Comprobar los totales con du y find](capturas/04-comprobar-con-du.png)

En esa captura, `find` suma **997912835** bytes y **3007** archivos, el mismo recuento que muestra `espaciodisco` (951,7 MB en 3007 archivos). `du -b --max-depth=1` da **997912986** bytes para `/home/box`: la diferencia son metadatos que `du` cuenta y esta herramienta no.

Velocidad (medida con `hyperfine`, 20 ejecuciones):

- En `/usr`: `espaciodisco` **174 ms**, frente a **137 ms** de `du -b --max-depth=1`.
- En `/home/box`: **9,9 ms**, frente a **7,4 ms**.

`du` es algo más rápido. `espaciodisco` cambia un poco de velocidad por una salida visual, con barras, tamaños y porcentajes.

---

## Seguridad

- **No borra nada.** Solo muestra. No mueve, no modifica y no vacía carpetas.
- Si una carpeta no se puede leer (por ejemplo, por permisos), **la omite** y avisa cuántos elementos quedaron fuera. El resto del análisis sigue.
- **No sigue enlaces simbólicos**, para no contar el mismo contenido dos veces ni entrar en un ciclo de atajos.

Puedes usarlo en tu carpeta personal o, si tienes permiso de lectura, en carpetas del sistema. Si no tienes permiso, verás el aviso de elementos omitidos, no un borrado ni un cambio.

---

## Limitaciones

- Blood está en **pre-alpha**. El lenguaje cambia sin compatibilidad hacia atrás antes de la 1.0. Aquí se usó la versión **0.0.28**.
- **Probado solo en Linux.**
- Blood en **Windows todavía es experimental**.
- No borra nada: solo muestra.
- Las rutas largas de archivos se acortan conservando la primera carpeta y el nombre del archivo.

---

## Preguntas frecuentes

**¿Esto me va a borrar archivos para liberar espacio?**  
No. `espaciodisco` solo lee y muestra. Tú decides después qué hacer, con las herramientas que ya uses (el explorador de archivos, `rm`, etc.). Esta guía no borra nada por ti.

**Escribí `espaciodisco` y dice «orden no encontrada».**  
Si acabas de compilar, usa `./espaciodisco` (con `./`) **dentro** de la carpeta del proyecto. Si el error es sobre `blood`, falta el PATH: vuelve al paso 4 de la instalación.

**`blood --version` no funciona después de instalar.**  
Cierra la terminal, ábrela de nuevo y prueba otra vez. Si añadiste la línea al `~/.bashrc`, esa línea solo se lee al abrir una terminal nueva. También puedes ejecutar `export PATH="$HOME/.blood/bin:$PATH"` en la terminal actual.

**Los números no coinciden con `du`.**  
Es esperable. `espaciodisco` suma el tamaño de los archivos normales, igual que `find <carpeta> -type f`. `du` además cuenta el tamaño de las carpetas y de los enlaces simbólicos, y cuenta una sola vez los archivos con enlaces duros. Por eso puede haber una pequeña diferencia.

**¿Por qué veo `0,0 %` junto a un tamaño que no es cero?**  
Porque ese elemento es muy pequeño comparado con el total. El porcentaje se muestra con un decimal. Mira la columna del tamaño.

**No veo colores.**  
Los colores se activan solos cuando la salida es una terminal. Si copias el resultado a un archivo o lo pasas a otro programa, usa `--color` si quieres conservarlos. Con `--sin-color` las barras se dibujan con `█` y `░`.

**Aparece un aviso de elementos que no se pudieron leer.**  
Alguna carpeta o archivo no se pudo abrir, casi siempre por permisos. Esos elementos no se cuentan. El resto del resultado sigue siendo válido.

**¿Puedo usarlo en Windows?**  
Este proyecto se ha **probado solo en Linux**. Blood en Windows todavía es experimental.

**Blood se ha actualizado y el proyecto ya no compila.**  
Blood está en pre-alpha y puede cambiar sin compatibilidad. Este código se escribió para **Blood 0.0.28**. Si una versión más nueva no lo acepta, instala 0.0.28 o consulta la guía de actualización de Blood (`blood guide upgrading`).

**¿Dónde está el programa compilado en GitHub?**  
No está. El archivo `espaciodisco` se genera en tu ordenador con `blood build --release` y no se sube al repositorio.

---

## Para quien quiera leer el código

| Archivo o carpeta | Qué es |
|---|---|
| `main.blood` | El programa completo, con comentarios en español. |
| `package.blood` | El nombre, la versión y el punto de entrada del paquete Blood. |
| `docs/COMO-FUNCIONA.md` | Explicación del código, sección por sección, para principiantes. |
| `capturas/` | Capturas reales de la terminal usando la herramienta. |
| `AGENTS.md` | Nota breve para agentes de programación que trabajen con Blood. |
| `LICENSE` | Licencia MIT. |

Si vas a modificar el código, Blood recomienda:

```sh
blood check
blood test
```

Después de cambiar algo, vuelve a compilar con `blood build --release`.

---

## Licencia

Este proyecto se publica con la licencia **MIT**. El texto completo está en el archivo [LICENSE](LICENSE).

En resumen: puedes usar, copiar, modificar y compartir el código, también en proyectos propios, siempre que conserves el aviso de copyright y la licencia. El software se ofrece tal cual, sin garantía.

Copyright (c) 2026 elfiltrotech
