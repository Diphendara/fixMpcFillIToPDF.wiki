Buenas! 

Si estás aquí es porque no tienes instalado Python y lo necesitas para recortar las imñagenes de MPCFill, acontinuación te dejo un tuto que he encontrado paso a paso para instalar Python (lenguaje de programación) y pip (el que instala las librerias, en este caso será solo para instalar pillow xD).

El tuto:

# Tutorial Detallado: Cómo instalar Python y Pip en Windows para Principiantes Absolutos

Este tutorial está pensado para personas sin conocimientos de informática. Te explicaremos **paso a paso** cómo instalar Python y Pip en Windows.

---

## 1. Abrir la terminal de Windows (Símbolo del sistema)

La terminal es un programa donde puedes escribir comandos para que el ordenador haga cosas, como instalar software o ejecutar programas. En Windows se llama **Símbolo del sistema** o **Command Prompt**.

**Pasos para abrirla:**

1. Presiona las teclas **`Windows + R`** al mismo tiempo.

   * Aparecerá una ventana llamada **Ejecutar**.
2. Escribe:

   ```
   cmd
   ```

   y pulsa **Enter**.

   * `cmd` es la abreviatura de **Command** y abre la terminal.
3. Otra forma de abrirla:

   * Haz clic en el botón de **Inicio** (abajo a la izquierda)
   * Escribe **cmd** o **Símbolo del sistema**
   * Haz clic en el resultado que aparece.
4. La terminal aparecerá como una ventana negra con letras blancas: eso es la terminal donde puedes escribir comandos.

---

## 2. Comprobar si Python ya está instalado

1. En la terminal, escribe:

   ```cmd
   python --version
   ```

   y presiona **Enter**.

2. Alternativamente, puedes probar:

   ```cmd
   py --version
   ```

3. Si aparece algo como `Python 3.12.0`, significa que Python ya está instalado.

4. Si aparece **“comando no reconocido”**, significa que Python no está instalado y debes seguir los pasos siguientes.

---

## 3. Descargar Python

1. Abre tu navegador de Internet (Chrome, Edge, Firefox, etc.).
2. Ve a la página oficial de Python: [https://www.python.org/downloads/](https://www.python.org/downloads/)
3. Verás un botón grande que dice **“Download Python 3.x.x”**. Haz clic en él para descargar el instalador.

---

## 4. Ejecutar el instalador

1. Busca el archivo que descargaste (normalmente en **Descargas**) y haz doble clic.
2. **¡Muy importante!** Antes de hacer clic en cualquier botón, marca la casilla:

   ```
   Add Python 3.x to PATH
   ```

   Esto permite que tu ordenador encuentre Python fácilmente desde la terminal.
3. Haz clic en **Install Now** (Instalación recomendada).

   * Esto instalará Python en tu ordenador.
4. Espera a que termine la instalación y haz clic en **Close** (Cerrar).

---

## 5. Verificar que Python funciona

1. Abre la terminal de nuevo.

2. Escribe:

   ```cmd
   python --version
   ```

3. Si ves un número de versión, significa que Python está instalado correctamente.

---

## 6. Verificar o instalar Pip

**Pip** es un programa que sirve para instalar librerías y paquetes adicionales de Python. Normalmente se instala automáticamente con Python 3.x.

1. Para comprobarlo, en la terminal escribe:

   ```cmd
   pip --version
   ```

2. Si ves un número de versión, significa que Pip ya está instalado.

3. Si da error, puedes instalarlo manualmente:

   * Descarga `get-pip.py` desde: [https://bootstrap.pypa.io/get-pip.py](https://bootstrap.pypa.io/get-pip.py)

   * Guarda el archivo en la carpeta **Descargas**.

   * Abre la terminal y escribe:

     ```cmd
     cd C:\Users\TuUsuario\Descargas
     ```

     Esto hace que la terminal busque en la carpeta Descargas.

   * Luego escribe:

     ```cmd
     python get-pip.py
     ```

   * Esto instalará Pip. Después escribe:

     ```cmd
     pip --version
     ```

     para confirmar que funciona.

---

## 7. Probar Python y Pip

1. Para abrir el intérprete de Python (donde puedes escribir código), en la terminal escribe:

   ```cmd
   python
   ```

   Verás algo así:

   ```
   Python 3.x.x (tags...) on win32
   Type "help", "copyright", "credits" or "license" for more information.
   >>>
   ```

2. Para salir, escribe:

   ```cmd
   exit()
   ```

   o presiona **Ctrl + Z** y luego **Enter**.

3. Para probar Pip, instala una librería sencilla:

   ```cmd
   pip install requests
   ```

   * Si se instala correctamente, significa que Pip funciona.

---
## 8. Lanzar comando para instalar Pillow
```cmd 
pip install pillow
```

✅ **¡Listo!** Ahora tienes Python y Pip funcionando en Windows, y puedes empezar a programar incluso si nunca antes habías usado la terminal.
