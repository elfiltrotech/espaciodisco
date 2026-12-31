# Cómo funciona espaciodisco

Este documento explica, paso a paso, **qué hace el código** de `main.blood`. Está pensado para quien nunca ha programado, o para quien programa en otro lenguaje y se acerca a Blood por primera vez.

No hace falta memorizar la sintaxis. En cada sección hay:

1. Una explicación en palabras sencillas.
2. Un fragmento corto del código real.
3. Qué ocurre cuando ejecutas el programa.

El programa **no borra ni modifica** archivos. Solo lee el disco y escribe un informe en la terminal.

---

## Índice

1. [El mapa del programa](#1-el-mapa-del-programa)
2. [Las fichas de datos](#2-las-fichas-de-datos)
3. [Leer lo que escribes en la terminal](#3-leer-lo-que-escribes-en-la-terminal)
4. [Recorrer carpetas y sumar tamaños](#4-recorrer-carpetas-y-sumar-tamaños)
5. [Dos modos: subcarpetas o archivos](#5-dos-modos-subcarpetas-o-archivos)
6. [Ordenar de mayor a menor](#6-ordenar-de-mayor-a-menor)
7. [Tamaños y porcentajes fáciles de leer](#7-tamaños-y-porcentajes-fáciles-de-leer)
8. [Nombres largos, columnas y alineación](#8-nombres-largos-columnas-y-alineación)
9. [Dibujar las barras de colores](#9-dibujar-las-barras-de-colores)
10. [Armar el informe final](#10-armar-el-informe-final)
11. [Errores: qué pasa si algo falla](#11-errores-qué-pasa-si-algo-falla)
12. [Qué no hace el programa](#12-qué-no-hace-el-programa)

---

## 1. El mapa del programa

Cuando escribes `./espaciodisco ~`, el ordenador arranca la función `main`. Esa función llama a `ejecutar`, que hace el trabajo, y traduce los fallos a un mensaje claro.

El recorrido completo es este:

```
Tú escribes un comando
        │
        ▼
   main()  →  ejecutar()
        │
        ├─ leer_opciones()     ¿qué carpeta? ¿cuántas filas? ¿colores?
        ├─ comprobar que la ruta es una carpeta
        ├─ recorrer y medir    sumar bytes de los archivos
        ├─ ordenar_desc()      de mayor a menor
        └─ dibujar el informe  barras, tamaños, porcentajes
```

Si pides `--ayuda`, el programa muestra el texto de ayuda y termina, sin mirar el disco.

---

## 2. Las fichas de datos

Un `struct` es una ficha con varios campos. El programa usa tres:

**`Entrada`**: una fila de la tabla (una subcarpeta o un archivo).

```blood
struct Entrada {
    nombre: str,      // lo que se ve, por ejemplo ".rustup/"
    ruta: str,        // la ruta completa en el disco
    es_dir: bool,     // true si es carpeta
    bytes: u64,       // tamaño en bytes
    archivos: u64,    // cuántos archivos hay dentro
}
```

**`Opciones`**: lo que pediste al ejecutar.

```blood
struct Opciones {
    ruta: str,
    top: u64,         // cuántas filas mostrar
    archivos: bool,   // true si usaste --archivos
    color: bool,
    ayuda: bool,
}
```

**`Total`**: un recuento mientras se recorre el disco.

```blood
struct Total {
    bytes: u64,
    archivos: u64,
    omitidos: u64,    // lo que no se pudo leer
}
```

Hay dos números fijos:

- `BARRA` vale **34**: cada barra mide 34 caracteres.
- `ANCHO_NOMBRE` vale **44**: un nombre más largo se recorta.

---

## 3. Leer lo que escribes en la terminal

Cuando ejecutas `./espaciodisco -n 6 ~`, el sistema entrega una lista de palabras. En Blood esa lista se pide con `std.os.args()`.

La función `leer_opciones` recorre esa lista, palabra por palabra:

```blood
if a == "-h" || a == "--ayuda" || a == "--help" {
    o.ayuda = true
} else {
    if a == "-a" || a == "--archivos" {
        o.archivos = true
    } else {
        if a == "--color" {
            o.color = true
        } else {
            if a == "--sin-color" {
                o.color = false
            } else {
                if a == "-n" || a == "--top" {
                    i += 1
                    if i >= args.len() { fail std.Malformed { at: i } }
                    o.top = std.num.parse_u64(args[i])?
```

Ideas importantes:

- `-n` o `--top` **necesitan un número detrás**. Si escribes solo `-n`, el programa falla con «opción no válida».
- Una palabra que empieza por `-` y no es una opción conocida también es un error.
- Solo se admite **una** carpeta. Dos rutas seguidas son un error.
- Si pides `-n 0`, el programa muestra al menos **1** fila: cero filas no tendría sentido.
- El color, por defecto, se enciende solo si la salida es una terminal (`std.sys.Stdio.is_tty(1)`).

Los valores de partida, si no dices nada, son: carpeta `.` (la actual), 10 filas, modo subcarpetas, y color automático.

---

## 4. Recorrer carpetas y sumar tamaños

Medir una carpeta significa: entrar en ella, entrar en sus subcarpetas, y **sumar el tamaño de cada archivo normal**.

Eso lo hace `medir`:

```blood
fn medir(ruta: str) -> Total needs { std.sys.Fs } fails { std.sys.IoError } {
    let t = Total { bytes: 0, archivos: 0, omitidos: 0 }
    let rep = std.fs_ops.walk_dir_report(ruta)?
    t.omitidos += rep.skipped.len()
    for e in rep.entries {
        if e.is_dir { continue }
        let st = std.sys.Fs.lstat(e.path) catch { std.sys.IoError { .. } => { t.omitidos += 1; continue } }
        if st.kind == .File {
            t.bytes += st.len
            t.archivos += 1
        }
    }
    move t
}
```

Qué hace cada línea, en orden:

1. Empieza el recuento a cero.
2. `walk_dir_report` recorre el árbol de carpetas. Si no pudo abrir algo, lo apunta en `skipped`.
3. Si el elemento es una carpeta, se salta: el espacio que nos interesa está en los **archivos**.
4. `lstat` pregunta el tamaño **sin seguir** un enlace simbólico (un atajo).
5. Si `lstat` falla, se suma 1 a `omitidos` y se sigue con el siguiente. Un permiso denegado no detiene el programa.
6. Solo se cuentan los elementos cuyo tipo es `.File` (archivo normal). Un enlace simbólico no entra en la suma.
7. Se suma el tamaño (`st.len`) y se cuenta un archivo más.

Por eso el total coincide con listar archivos normales con `find` y sumar sus tamaños. `du` puede dar un número un poco distinto, porque además cuenta carpetas, enlaces, y trata de otra forma los enlaces duros.

---

## 5. Dos modos: subcarpetas o archivos

Dentro de `ejecutar`, después de leer las opciones, el programa elige uno de dos caminos.

### Modo normal (sin `--archivos`)

Mira solo el **primer nivel** de la carpeta que pediste:

- Si un elemento es una **subcarpeta**, llama a `medir` para sumar todo lo que hay dentro, y crea una fila con el nombre terminado en `/`.
- Si es un **archivo suelto**, crea una fila con el tamaño de ese archivo.
- Si es un enlace simbólico, no lo cuenta.

```blood
for d in std.sys.Fs.list(base)? {
    let ruta = std.path.join(base, d.name)
    let st = std.sys.Fs.lstat(ruta) catch { std.sys.IoError { .. } => { total.omitidos += 1; continue } }
    if st.kind == .Dir {
        let t = medir(ruta)?
        total.bytes += t.bytes
        total.archivos += t.archivos
        total.omitidos += t.omitidos
        filas.push(Entrada { nombre: "${d.name}/", ruta, es_dir: true, bytes: t.bytes, archivos: t.archivos })
    } else {
        if st.kind == .File {
            total.bytes += st.len
            total.archivos += 1
            filas.push(Entrada { nombre: d.name.clone(), ruta, es_dir: false, bytes: st.len, archivos: 1 })
        }
    }
}
```

Así, `./espaciodisco ~` te dice qué **subcarpetas** de tu carpeta personal ocupan más, no cada archivo uno a uno.

### Modo `--archivos`

Recorre **todo** el árbol, en cualquier nivel, y cada archivo normal se convierte en una fila. El nombre que se muestra es la ruta relativa a la carpeta de partida:

```blood
let nombre = std.path.relative(base, e.path)
filas.push(Entrada { nombre, ruta: e.path.clone(), es_dir: false, bytes: st.len, archivos: 1 })
```

Así, `./espaciodisco -a -n 6 ~` te dice cuáles son los 6 archivos más grandes dentro de tu carpeta personal, estén donde estén.

En los dos modos, los bytes y el número de archivos se van acumulando en `total`. Ese total es el que aparece debajo del título, y es la base de los porcentajes.

---

## 6. Ordenar de mayor a menor

Cuando ya están todas las filas, se ordenan:

```blood
fn ordenar_desc(mut v: Vec<Entrada>) {
    v.sort_by { (a: Entrada, b: Entrada) -> Ordering =>
        if a.bytes == b.bytes { std.text.cmp(a.nombre, b.nombre) } else { b.bytes.cmp(a.bytes) }
    }
}
```

La regla es:

1. Primero, el que **más bytes** ocupa (`b.bytes` comparado con `a.bytes` pone el mayor delante).
2. Si dos ocupan exactamente lo mismo, se ordenan por **nombre**, para que el resultado sea estable y fácil de comparar.

Después de ordenar, la primera fila es siempre la más grande. Esa fila se usa para dibujar la barra más larga.

---

## 7. Tamaños y porcentajes fáciles de leer

Un disco habla en bytes. Un millón de bytes es incómodo de leer. La función `tamano` convierte el número a B, KB, MB, GB o TB:

```blood
fn tamano(b: u64) -> str {
    let unidades = ["B", "KB", "MB", "GB", "TB"]
    if b < 1024 { return "$b B" }
    let valor = b.to_f64()
    let u: u64 = 0
    while valor >= 1024.0 && u < 4 {
        valor = valor / 1024.0
        u += 1
    }
    let decimas = (valor * 10.0 + 0.5).to_u64()
    "${decimas / 10},${decimas % 10} ${unidades[u]}"
}
```

- Si ocupa menos de 1024 bytes, se muestra en bytes: `807 B`.
- Si no, se divide entre 1024 hasta que el número quede por debajo de 1024, y se sube de unidad.
- Se redondea a **un decimal**.
- El decimal se escribe con **coma**, como en español: `581,0 MB`.

Las unidades son **binarias** (1 KB = 1024 B), las mismas que usa `du -h`.

El porcentaje se calcula así:

```blood
fn porcentaje(parte: u64, total: u64) -> str {
    if total == 0 { return "0,0 %" }
    let d = (parte.to_f64() * 1000.0 / total.to_f64() + 0.5).to_u64()
    "${d / 10},${d % 10} %"
}
```

Si la carpeta está vacía (total 0), se muestra `0,0 %` para no dividir entre cero. Si no, se calcula el porcentaje con un decimal. Un archivo pequeño puede salir como `0,0 %` aunque ocupe algo: el tamaño de al lado sigue estando.

---

## 8. Nombres largos, columnas y alineación

La terminal tiene un ancho limitado. Si un nombre es enorme, empujaría las barras y los números. Por eso existe `recortar`:

- Si el nombre cabe en 44 caracteres, se deja igual.
- En modo normal, se corta por el final y se añade `…`.
- En modo `--archivos`, se intenta conservar la **primera carpeta** y el **final de la ruta** (donde está el nombre del archivo). Ejemplo: `.rustup/…/libLLVM.so.23.1-rust-1.101.0-stable`.

Para contar caracteres se usa `ancho`, que recorre el texto carácter a carácter. Así una `á` o el símbolo `…` cuentan como un carácter, aunque en memoria ocupen más de un byte.

Luego `relleno` añade espacios a la derecha del nombre, y `derecha` añade espacios a la izquierda de los números. El resultado es una tabla con columnas rectas: nombres, barras, tamaños y porcentajes.

---

## 9. Dibujar las barras de colores

La barra de una fila se calcula respecto al elemento **más grande** de la lista, no respecto al total:

```blood
if maximo > 0 {
    llenos = (parte.to_f64() * BARRA.to_f64() / maximo.to_f64() + 0.5).to_u64()
}
if parte > 0 && llenos == 0 { llenos = 1 }
if llenos > BARRA { llenos = BARRA }
```

- Si esta fila ocupa lo mismo que la más grande, la barra sale llena (34 caracteres).
- Si ocupa la mitad, la barra sale a medias, más o menos.
- Si ocupa algo pero tan poco que el redondeo daría 0, se pinta **al menos 1** carácter, para que no desaparezca.
- Si ocupa 0, la barra queda vacía.

Hay 8 colores. La primera fila usa rojo, la segunda naranja, la tercera amarillo, y así. Si hay más de 8 filas, la paleta vuelve a empezar:

```blood
fn color_fila(i: u64) -> str {
    let paleta = ["239;68;68", "249;115;22", "234;179;8", "34;197;94", "20;184;166", "59;130;246", "139;92;246", "236;72;153"]
    paleta[i % paleta.len()].clone()
}
```

Cada color son tres números: rojo, verde y azul.

**Con color**, la terminal recibe códigos especiales (ANSI). No se imprimen letras de colores: se imprimen **espacios** con el fondo pintado. La parte llena usa el color de la fila; la parte vacía usa un gris oscuro.

**Sin color**, se usan bloques de texto: `█` para lo lleno y `░` para lo vacío.

El título lleva una marca `▌` en rojo, el total va en un gris suave, y el resto del texto en el color normal de la terminal.

---

## 10. Armar el informe final

`ejecutar` no imprime línea a línea. Va juntando todo el texto en una variable llamada `salida` y, al final, lo escribe de una vez con `std.sys.Stdio.write_out`.

El orden del informe es:

1. Una línea en blanco.
2. El título: `¿Qué ocupa espacio en …` o `Archivos más grandes en …`.
3. El total: tamaño y número de archivos.
4. Hasta `top` filas (10 por defecto), ya ordenadas.
5. Si sobran elementos, una línea `… y N elementos más` con el tamaño de lo que no se mostró.
6. Si hubo elementos ilegibles, el aviso de omitidos.
7. Otra línea en blanco.

Fragmento de una fila:

```blood
salida.push("  $nombre  ${barra(f.bytes, maximo, i, o.color)}  ${derecha(tamano(f.bytes), 10)}  $tenue${derecha(porcentaje(f.bytes, total.bytes), 7)}$fin\n")
```

Ahí se juntan, en este orden: nombre alineado, barra, tamaño, porcentaje.

---

## 11. Errores: qué pasa si algo falla

`main` envuelve el trabajo en `try` / `catch`. Según el tipo de fallo, el mensaje y el código de salida cambian:

```blood
pub fn main() -> u8 needs { std.sys.Stdio, std.sys.Fs, std.sys.Env } {
    try {
        ejecutar()?
        0
    } catch {
        std.sys.IoError { kind, path } => {
            std.sys.Stdio.eprintln("espaciodisco: no se pudo leer '$path' ($kind)")
            1
        },
        std.Overflow { .. } | std.Malformed { .. } => {
            std.sys.Stdio.eprintln("espaciodisco: opción no válida\n")
            std.sys.Stdio.eprintln(ayuda())
            2
        },
    }
}
```

| Situación | Qué ves | Código |
|---|---|---|
| Todo fue bien | El informe | `0` |
| La carpeta no existe, no se puede leer, o la ruta no es una carpeta | `no se pudo leer '…'` | `1` |
| Opción desconocida, falta el número de `-n`, o un número imposible | `opción no válida` y la ayuda | `2` |

Hay fallos más suaves, que **no** detienen el programa:

- Una subcarpeta sin permiso de lectura se omite y se cuenta en `omitidos`.
- Un archivo que no se puede consultar con `lstat` también se omite.

Al terminar, si `omitidos` es mayor que cero, el informe incluye:

```
(N elementos no se pudieron leer y no se cuentan)
```

Antes de medir, el programa comprueba que la ruta pedida es una carpeta:

```blood
let raiz = std.sys.Fs.stat(o.ruta)?
if raiz.kind != .Dir {
    fail std.sys.IoError { kind: .NotDir, path: o.ruta.clone() }
}
```

Si le pasas un archivo (por ejemplo `/etc/passwd`), responde que no es un directorio y sale con código 1.

---

## 12. Qué no hace el programa

Conviene tenerlo claro, porque a veces se espera de más de una herramienta de disco:

- **No borra** archivos ni carpetas.
- **No mueve** nada.
- **No sigue** enlaces simbólicos.
- **No muestra** un gráfico de ventana: solo texto en la terminal.
- **No sustituye** a una copia de seguridad. Te dice qué ocupa espacio; la decisión de qué conservar es tuya.

Si quieres seguir leyendo el código, abre `main.blood`: cada bloque tiene comentarios en español que dicen lo mismo que este documento, junto a las líneas reales.

Para usarlo desde cero (instalar Blood, compilar y leer el resultado), ve al [README](../README.md).
