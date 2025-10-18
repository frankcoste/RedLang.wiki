# Preguntas Frecuentes (FAQ)

Respuestas a las preguntas más comunes sobre RedLang.

## 📋 Índice

- [General](#general)
- [Instalación](#instalación)
- [Sintaxis](#sintaxis)
- [Compilación](#compilación)
- [Errores Comunes](#errores-comunes)
- [Rendimiento](#rendimiento)
- [Desarrollo](#desarrollo)

---

## 🌐 General

### ¿Qué es RedLang?

RedLang es un lenguaje de programación compilado que genera código nativo mediante LLVM IR. Está diseñado para ser fácil de aprender pero lo suficientemente potente para proyectos reales.

### ¿Por qué crear otro lenguaje?

RedLang fue creado como proyecto educativo para:
- Demostrar cómo funciona un compilador moderno
- Explorar la integración con LLVM
- Proporcionar una sintaxis clara para principiantes
- Servir como base para experimentación con compiladores

### ¿Es RedLang de código abierto?

Sí, RedLang está bajo licencia MIT. Puedes usarlo, modificarlo y distribuirlo libremente.

### ¿Dónde puedo reportar bugs?

Abre un [Issue en GitHub](https://github.com/tu-usuario/redlang/issues) con:
- Descripción del problema
- Código que causa el error
- Sistema operativo y versiones
- Mensaje de error completo

---

## 💻 Instalación

### ¿Funciona en Windows?

Sí, pero necesitas WSL2 (Windows Subsystem for Linux). LLVM no está completamente operativo en Windows nativo para este proyecto.

**Pasos:**
1. Instala WSL2: `wsl --install -d Ubuntu-22.04`
2. Sigue la [guía de instalación](Installation) dentro de Ubuntu

### ¿Por qué necesito LLVM 20.1.2 específicamente?

El proyecto usa **LLVMSharp** versión 20.1.2, que requiere la versión correspondiente de LLVM. Usar versiones incompatibles puede causar errores de enlace.

### Error: "dotnet: command not found"

**Solución:**
```bash
# Verificar si está instalado
which dotnet

# Si no está, instalarlo
wget https://dot.net/v1/dotnet-install.sh
chmod +x dotnet-install.sh
./dotnet-install.sh --channel 8.0

# Agregar al PATH
export PATH="$PATH:$HOME/.dotnet"
echo 'export PATH="$PATH:$HOME/.dotnet"' >> ~/.bashrc
```

### Error: "clang: command not found"

**Solución:**
```bash
# Instalar clang
sudo apt update
sudo apt install clang-20

# O usando el script oficial
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 20
```

### ¿Puedo usar Visual Studio en Windows?

Sí, pero debes:
1. Tener WSL2 instalado
2. Usar la extensión "Remote - WSL" en VS Code
3. Desarrollar dentro del entorno WSL

---

## 📝 Sintaxis

### ¿Por qué usar `declare` en lugar de `var`?

Para hacer la declaración explícita y clara. `declare` indica claramente que estás creando una nueva variable.

### ¿RedLang distingue mayúsculas/minúsculas?

Sí, RedLang es case-sensitive:
```redlang
declare nombre: s = "Ana";
declare Nombre: s = "Pedro";  // Variable diferente
```

### ¿Puedo declarar variables sin tipo?

No, RedLang usa tipado estático. Debes especificar el tipo:
```redlang
// ❌ Error
declare x = 5;

// ✅ Correcto
declare x: i = 5;
```

### ¿Cómo declaro constantes?

Actualmente RedLang no tiene constantes nativas. Usa convención de nombres:
```redlang
// Convención: MAYÚSCULAS para "constantes"
declare PI: f = 3.14159;
declare MAX_SIZE: i = 100;
```

### ¿Puedo tener funciones con el mismo nombre (sobrecarga)?

No, RedLang no soporta sobrecarga de funciones actualmente. Cada función debe tener un nombre único:
```redlang
// ❌ Error
func suma(a: i, b: i) : i { give a + b; }
func suma(a: f, b: f) : f { give a + b; }

// ✅ Correcto
func suma_enteros(a: i, b: i) : i { give a + b; }
func suma_flotantes(a: f, b: f) : f { give a + b; }
```

### ¿Cómo concateno strings?

Actualmente no hay operador de concatenación directo. Usa múltiples `show()`:
```redlang
declare nombre: s = "Ana";
show("Hola, ");
show(nombre);
show("!");
```

---

## 🔧 Compilación

### ¿Cuánto tarda en compilar?

Para programas pequeños (~100 líneas): **100-200ms**
Para programas medianos (~500 líneas): **500ms-1s**
Para programas grandes (~1000+ líneas): **1-3s**

### ¿El ejecutable es portable?

El ejecutable generado depende de:
- Sistema operativo (Linux/Windows)
- Arquitectura (x86-64)
- Librerías del sistema (libc)

No es completamente portable entre sistemas operativos diferentes.

### ¿Cómo optimizo mi código?

LLVM ya aplica optimizaciones básicas. Para más:
```bash
# Compilar con optimizaciones
clang -O3 output.ll -o output.exe
```

Niveles:
- `-O0`: Sin optimización (más rápido de compilar)
- `-O1`: Optimizaciones básicas
- `-O2`: Optimizaciones moderadas
- `-O3`: Optimizaciones agresivas
- `-Os`: Optimizar tamaño

### ¿Puedo ver el código ensamblador generado?

Sí:
```bash
# Generar ensamblador x86-64
clang -S output.ll -o output.s

# Ver el archivo
cat output.s
```

### Error: "undefined reference to printf"

**Causa:** El linker no encuentra la función printf.

**Solución:**
```bash
# Asegurarse de enlazar con libc
clang output.ll -o output.exe

# Si persiste
clang output.ll -lc -o output.exe
```

---

## ⚠️ Errores Comunes

### Error: "Variable 'x' no declarada"

**Causa:** Intentas usar una variable antes de declararla.

**Solución:**
```redlang
// ❌ Error
show(x);
declare x: i = 5;

// ✅ Correcto
declare x: i = 5;
show(x);
```

### Error: "Se esperaba ';'"

**Causa:** Falta punto y coma al final de la línea.

**Solución:**
```redlang
// ❌ Error
declare x: i = 5
show(x)

// ✅ Correcto
declare x: i = 5;
show(x);
```

### Error: "Función 'suma' no definida"

**Causa:** Llamas a una función antes de definirla.

**Solución:**
```redlang
// ❌ Error
declare resultado: i = suma(5, 3);

func suma(a: i, b: i) : i {
    give a + b;
}

// ✅ Correcto
func suma(a: i, b: i) : i {
    give a + b;
}

declare resultado: i = suma(5, 3);
```

### Error: "Tipo incompatible"

**Causa:** Asignas un valor de un tipo a una variable de otro tipo.

**Solución:**
```redlang
// ❌ Error
declare edad: i = "25";  // String a entero

// ✅ Correcto
declare edad: i = 25;
```

### Mi programa no imprime nada

**Causa:** Olvidaste usar `show()`.

**Solución:**
```redlang
// ❌ No imprime
declare mensaje: s = "Hola";

// ✅ Imprime
declare mensaje: s = "Hola";
show(mensaje);
```

### Array fuera de límites

**Causa:** Accedes a un índice que no existe.

**Solución:**
```redlang
declare numeros: array[i];

// Llenar primero
set numeros[0] = 10;
set numeros[1] = 20;

// Luego acceder
declare valor: i = numeros[0];  // ✅ OK
declare valor2: i = numeros[5]; // ⚠️ Puede fallar
```

---

## 🚀 Rendimiento

### ¿RedLang es rápido?

Sí, al compilar a código nativo mediante LLVM, RedLang genera código optimizado comparable a C en muchos casos.

**Benchmarks aproximados:**
- Fibonacci(40): ~1-2 segundos
- Loop de 1M iteraciones: ~10-50ms
- Operaciones matemáticas: velocidad nativa

### ¿Cómo compara con otros lenguajes?

| Lenguaje | Velocidad Relativa | Compilación |
|----------|-------------------|-------------|
| C | 1.0x (baseline) | Compilado |
| RedLang | 1.0-1.5x | Compilado |
| Python | 50-100x | Interpretado |
| JavaScript | 5-10x | JIT |

*Nota: Benchmarks aproximados, varían según caso de uso*

### ¿Puedo hacer programas grandes?

Sí, pero considera:
- RedLang es joven, puede tener limitaciones
- No tiene sistema de módulos aún
- Todo va en un solo archivo

Para proyectos grandes (>1000 líneas), espera a futuras versiones con módulos.

---

## 👨‍💻 Desarrollo

### ¿Cómo contribuyo?

1. Fork el repositorio
2. Crea una rama: `git checkout -b mi-feature`
3. Haz commits: `git commit -m "Agrega feature X"`
4. Push: `git push origin mi-feature`
5. Abre un Pull Request

Ver [Contributing](Contributing) para más detalles.

### ¿Qué features están planeados?

Ver el [Roadmap](Roadmap) completo. Próximamente:
- Sistema de módulos/imports
- Strings interpolados
- Structs/clases básicas
- Mejor manejo de errores
- Standard library

### ¿Puedo usar RedLang en producción?

RedLang está en **fase experimental**. No se recomienda para producción aún:
- Puede tener bugs
- Sintaxis puede cambiar
- Falta documentación completa
- No hay biblioteca estándar

Úsalo para:
- Aprendizaje
- Experimentación
- Prototipos
- Proyectos personales

### ¿Cómo reporto un bug?

Abre un [Issue](https://github.com/tu-usuario/redlang/issues/new) con:

**Plantilla:**
```markdown
Descripción
[Describe el bug]

Código para Reproducir
// Código que causa el error


Comportamiento Esperado
[Qué debería pasar]

Comportamiento Actual
[Qué pasa realmente]

Entorno
- OS: Ubuntu 22.04
- .NET: 8.0.1
- LLVM: 20.1.2

## Error Completo
[Mensaje de error completo]
```

### ¿Dónde puedo hacer preguntas?

**Canales disponibles:**

- **Issues:** Para reportar bugs y solicitar features
- **Discussions:** Para preguntas generales y ayuda
- **Wiki:** Para consultar documentación

---

## 🔗 Recursos Adicionales

Continúa aprendiendo con estos recursos:

- [Tutorial Básico](Basic-Tutorial) - Aprende los fundamentos
- [Ejemplos de Código](Code-Examples) - Programas completos
- [Referencia de Sintaxis](Syntax-Reference) - Sintaxis completa

---

## ❓ ¿No encontraste tu respuesta?

Sigue estos pasos:

1. Busca en [Issues cerrados](https://github.com/tu-usuario/redlang/issues?q=is%3Aissue+is%3Aclosed) - Tal vez ya fue respondida
2. Pregunta en [Discussions](https://github.com/tu-usuario/redlang/discussions) - La comunidad puede ayudarte
3. Abre un [nuevo Issue](https://github.com/tu-usuario/redlang/issues/new) - Si es un bug o feature request

---

*Última actualización: Octubre 2025*