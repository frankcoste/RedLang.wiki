<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Preguntas Frecuentes (FAQ)</h1>
<p>Respuestas a las preguntas más comunes sobre RedLang.</p>
<h2>📋 Índice</h2>
<ul>
<li><a href="https://claude.ai/chat/8b40dc5b-d87d-41a2-a0d0-a12e28b4eb0c#general">General</a></li>
<li><a href="https://claude.ai/chat/8b40dc5b-d87d-41a2-a0d0-a12e28b4eb0c#instalaci%C3%B3n">Instalación</a></li>
<li><a href="https://claude.ai/chat/8b40dc5b-d87d-41a2-a0d0-a12e28b4eb0c#sintaxis">Sintaxis</a></li>
<li><a href="https://claude.ai/chat/8b40dc5b-d87d-41a2-a0d0-a12e28b4eb0c#compilaci%C3%B3n">Compilación</a></li>
<li><a href="https://claude.ai/chat/8b40dc5b-d87d-41a2-a0d0-a12e28b4eb0c#errores-comunes">Errores Comunes</a></li>
<li><a href="https://claude.ai/chat/8b40dc5b-d87d-41a2-a0d0-a12e28b4eb0c#rendimiento">Rendimiento</a></li>
<li><a href="https://claude.ai/chat/8b40dc5b-d87d-41a2-a0d0-a12e28b4eb0c#desarrollo">Desarrollo</a></li>
</ul>
<hr>
<h2>🌐 General</h2>
<h3>¿Qué es RedLang?</h3>
<p>RedLang es un lenguaje de programación compilado que genera código nativo mediante LLVM IR. Está diseñado para ser fácil de aprender pero lo suficientemente potente para proyectos reales.</p>
<h3>¿Por qué crear otro lenguaje?</h3>
<p>RedLang fue creado como proyecto educativo para:</p>
<ul>
<li>Demostrar cómo funciona un compilador moderno</li>
<li>Explorar la integración con LLVM</li>
<li>Proporcionar una sintaxis clara para principiantes</li>
<li>Servir como base para experimentación con compiladores</li>
</ul>
<h3>¿Es RedLang de código abierto?</h3>
<p>Sí, RedLang está bajo licencia MIT. Puedes usarlo, modificarlo y distribuirlo libremente.</p>
<h3>¿Dónde puedo reportar bugs?</h3>
<p>Abre un <a href="https://github.com/tu-usuario/redlang/issues">Issue en GitHub</a> con:</p>
<ul>
<li>Descripción del problema</li>
<li>Código que causa el error</li>
<li>Sistema operativo y versiones</li>
<li>Mensaje de error completo</li>
</ul>
<hr>
<h2>💻 Instalación</h2>
<h3>¿Funciona en Windows?</h3>
<p>Sí, pero necesitas WSL2 (Windows Subsystem for Linux). LLVM no está completamente operativo en Windows nativo para este proyecto.</p>
<p><strong>Pasos:</strong></p>
<ol>
<li>Instala WSL2: <code>wsl --install -d Ubuntu-22.04</code></li>
<li>Sigue la <a href="https://claude.ai/chat/Installation">guía de instalación</a> dentro de Ubuntu</li>
</ol>
<h3>¿Por qué necesito LLVM 20.1.2 específicamente?</h3>
<p>El proyecto usa <strong>LLVMSharp</strong> versión 20.1.2, que requiere la versión correspondiente de LLVM. Usar versiones incompatibles puede causar errores de enlace.</p>
<h3>Error: "dotnet: command not found"</h3>
<p><strong>Solución:</strong></p>
<pre><code class="language-bash"># Verificar si está instalado
which dotnet

# Si no está, instalarlo
wget https://dot.net/v1/dotnet-install.sh
chmod +x dotnet-install.sh
./dotnet-install.sh --channel 8.0

# Agregar al PATH
export PATH="$PATH:$HOME/.dotnet"
echo 'export PATH="$PATH:$HOME/.dotnet"' &gt;&gt; ~/.bashrc
</code></pre>
<h3>Error: "clang: command not found"</h3>
<p><strong>Solución:</strong></p>
<pre><code class="language-bash"># Instalar clang
sudo apt update
sudo apt install clang-20

# O usando el script oficial
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 20
</code></pre>
<h3>¿Puedo usar Visual Studio en Windows?</h3>
<p>Sí, pero debes:</p>
<ol>
<li>Tener WSL2 instalado</li>
<li>Usar la extensión "Remote - WSL" en VS Code</li>
<li>Desarrollar dentro del entorno WSL</li>
</ol>
<hr>
<h2>📝 Sintaxis</h2>
<h3>¿Por qué usar <code>declare</code> en lugar de <code>var</code>?</h3>
<p>Para hacer la declaración explícita y clara. <code>declare</code> indica claramente que estás creando una nueva variable.</p>
<h3>¿RedLang distingue mayúsculas/minúsculas?</h3>
<p>Sí, RedLang es case-sensitive:</p>
<pre><code class="language-redlang">declare nombre: s = "Ana";
declare Nombre: s = "Pedro";  // Variable diferente
</code></pre>
<h3>¿Puedo declarar variables sin tipo?</h3>
<p>No, RedLang usa tipado estático. Debes especificar el tipo:</p>
<pre><code class="language-redlang">// ❌ Error
declare x = 5;

// ✅ Correcto
declare x: i = 5;
</code></pre>
<h3>¿Cómo declaro constantes?</h3>
<p>Actualmente RedLang no tiene constantes nativas. Usa convención de nombres:</p>
<pre><code class="language-redlang">// Convención: MAYÚSCULAS para "constantes"
declare PI: f = 3.14159;
declare MAX_SIZE: i = 100;
</code></pre>
<h3>¿Puedo tener funciones con el mismo nombre (sobrecarga)?</h3>
<p>No, RedLang no soporta sobrecarga de funciones actualmente. Cada función debe tener un nombre único:</p>
<pre><code class="language-redlang">// ❌ Error
func suma(a: i, b: i) : i { give a + b; }
func suma(a: f, b: f) : f { give a + b; }

// ✅ Correcto
func suma_enteros(a: i, b: i) : i { give a + b; }
func suma_flotantes(a: f, b: f) : f { give a + b; }
</code></pre>
<h3>¿Cómo concateno strings?</h3>
<p>Actualmente no hay operador de concatenación directo. Usa múltiples <code>show()</code>:</p>
<pre><code class="language-redlang">declare nombre: s = "Ana";
show("Hola, ");
show(nombre);
show("!");
</code></pre>
<hr>
<h2>🔧 Compilación</h2>
<h3>¿Cuánto tarda en compilar?</h3>
<p>Para programas pequeños (~100 líneas): <strong>100-200ms</strong>
Para programas medianos (~500 líneas): <strong>500ms-1s</strong>
Para programas grandes (~1000+ líneas): <strong>1-3s</strong></p>
<h3>¿El ejecutable es portable?</h3>
<p>El ejecutable generado depende de:</p>
<ul>
<li>Sistema operativo (Linux/Windows)</li>
<li>Arquitectura (x86-64)</li>
<li>Librerías del sistema (libc)</li>
</ul>
<p>No es completamente portable entre sistemas operativos diferentes.</p>
<h3>¿Cómo optimizo mi código?</h3>
<p>LLVM ya aplica optimizaciones básicas. Para más:</p>
<pre><code class="language-bash"># Compilar con optimizaciones
clang -O3 output.ll -o output.exe
</code></pre>
<p>Niveles:</p>
<ul>
<li><code>-O0</code>: Sin optimización (más rápido de compilar)</li>
<li><code>-O1</code>: Optimizaciones básicas</li>
<li><code>-O2</code>: Optimizaciones moderadas</li>
<li><code>-O3</code>: Optimizaciones agresivas</li>
<li><code>-Os</code>: Optimizar tamaño</li>
</ul>
<h3>¿Puedo ver el código ensamblador generado?</h3>
<p>Sí:</p>
<pre><code class="language-bash"># Generar ensamblador x86-64
clang -S output.ll -o output.s

# Ver el archivo
cat output.s
</code></pre>
<h3>Error: "undefined reference to printf"</h3>
<p><strong>Causa:</strong> El linker no encuentra la función printf.</p>
<p><strong>Solución:</strong></p>
<pre><code class="language-bash"># Asegurarse de enlazar con libc
clang output.ll -o output.exe

# Si persiste
clang output.ll -lc -o output.exe
</code></pre>
<hr>
<h2>⚠️ Errores Comunes</h2>
<h3>Error: "Variable 'x' no declarada"</h3>
<p><strong>Causa:</strong> Intentas usar una variable antes de declararla.</p>
<p><strong>Solución:</strong></p>
<pre><code class="language-redlang">// ❌ Error
show(x);
declare x: i = 5;

// ✅ Correcto
declare x: i = 5;
show(x);
</code></pre>
<h3>Error: "Se esperaba ';'"</h3>
<p><strong>Causa:</strong> Falta punto y coma al final de la línea.</p>
<p><strong>Solución:</strong></p>
<pre><code class="language-redlang">// ❌ Error
declare x: i = 5
show(x)

// ✅ Correcto
declare x: i = 5;
show(x);
</code></pre>
<h3>Error: "Función 'suma' no definida"</h3>
<p><strong>Causa:</strong> Llamas a una función antes de definirla.</p>
<p><strong>Solución:</strong></p>
<pre><code class="language-redlang">// ❌ Error
declare resultado: i = suma(5, 3);

func suma(a: i, b: i) : i {
    give a + b;
}

// ✅ Correcto
func suma(a: i, b: i) : i {
    give a + b;
}

declare resultado: i = suma(5, 3);
</code></pre>
<h3>Error: "Tipo incompatible"</h3>
<p><strong>Causa:</strong> Asignas un valor de un tipo a una variable de otro tipo.</p>
<p><strong>Solución:</strong></p>
<pre><code class="language-redlang">// ❌ Error
declare edad: i = "25";  // String a entero

// ✅ Correcto
declare edad: i = 25;
</code></pre>
<h3>Mi programa no imprime nada</h3>
<p><strong>Causa:</strong> Olvidaste usar <code>show()</code>.</p>
<p><strong>Solución:</strong></p>
<pre><code class="language-redlang">// ❌ No imprime
declare mensaje: s = "Hola";

// ✅ Imprime
declare mensaje: s = "Hola";
show(mensaje);
</code></pre>
<h3>Array fuera de límites</h3>
<p><strong>Causa:</strong> Accedes a un índice que no existe.</p>
<p><strong>Solución:</strong></p>
<pre><code class="language-redlang">declare numeros: array[i];

// Llenar primero
set numeros[0] = 10;
set numeros[1] = 20;

// Luego acceder
declare valor: i = numeros[0];  // ✅ OK
declare valor2: i = numeros[5]; // ⚠️ Puede fallar
</code></pre>
<hr>
<h2>🚀 Rendimiento</h2>
<h3>¿RedLang es rápido?</h3>
<p>Sí, al compilar a código nativo mediante LLVM, RedLang genera código optimizado comparable a C en muchos casos.</p>
<p><strong>Benchmarks aproximados:</strong></p>
<ul>
<li>Fibonacci(40): ~1-2 segundos</li>
<li>Loop de 1M iteraciones: ~10-50ms</li>
<li>Operaciones matemáticas: velocidad nativa</li>
</ul>
<h3>¿Cómo compara con otros lenguajes?</h3>

Lenguaje | Velocidad Relativa | Compilación
-- | -- | --
C | 1.0x (baseline) | Compilado
RedLang | 1.0-1.5x | Compilado
Python | 50-100x | Interpretado
JavaScript | 5-10x | JIT


<p><em>Nota: Benchmarks aproximados, varían según caso de uso</em></p>
<h3>¿Puedo hacer programas grandes?</h3>
<p>Sí, pero considera:</p>
<ul>
<li>RedLang es joven, puede tener limitaciones</li>
<li>No tiene sistema de módulos aún</li>
<li>Todo va en un solo archivo</li>
</ul>
<p>Para proyectos grandes (&gt;1000 líneas), espera a futuras versiones con módulos.</p>
<hr>
<h2>👨‍💻 Desarrollo</h2>
<h3>¿Cómo contribuyo?</h3>
<ol>
<li>Fork el repositorio</li>
<li>Crea una rama: <code>git checkout -b mi-feature</code></li>
<li>Haz commits: <code>git commit -m "Agrega feature X"</code></li>
<li>Push: <code>git push origin mi-feature</code></li>
<li>Abre un Pull Request</li>
</ol>
<p>Ver <a href="https://claude.ai/chat/Contributing">Contributing</a> para más detalles.</p>
<h3>¿Qué features están planeados?</h3>
<p>Ver el <a href="https://claude.ai/chat/Roadmap">Roadmap</a> completo. Próximamente:</p>
<ul>
<li>Sistema de módulos/imports</li>
<li>Strings interpolados</li>
<li>Structs/clases básicas</li>
<li>Mejor manejo de errores</li>
<li>Standard library</li>
</ul>
<h3>¿Puedo usar RedLang en producción?</h3>
<p>RedLang está en <strong>fase experimental</strong>. No se recomienda para producción aún:</p>
<ul>
<li>Puede tener bugs</li>
<li>Sintaxis puede cambiar</li>
<li>Falta documentación completa</li>
<li>No hay biblioteca estándar</li>
</ul>
<p>Úsalo para:</p>
<ul>
<li>Aprendizaje</li>
<li>Experimentación</li>
<li>Prototipos</li>
<li>Proyectos personales</li>
</ul>
<h3>¿Cómo reporto un bug?</h3>
<p>Abre un <a href="https://github.com/tu-usuario/redlang/issues/new">Issue</a> con:</p>
<p><strong>Plantilla:</strong></p>
<pre><code class="language-markdown">
## Descripción
[Describe el bug]

## Código para Reproducir
```redlang
// Código que causa el error
```

## Comportamiento Esperado
[Qué debería pasar]

## Comportamiento Actual
[Qué pasa realmente]

## Entorno
- OS: Ubuntu 22.04
- .NET: 8.0.1
- LLVM: 20.1.2

## Error Completo

[Mensaje de error completo]

¿Dónde puedo hacer preguntas?

Issues: Para bugs y features
Discussions: Para preguntas generales
Wiki: Para documentación


🔗 Recursos Adicionales

[Tutorial Básico](https://github.com/frankcoste/RedLang/wiki/Basic-Tutorial) - Aprende los fundamentos
[Ejemplos](https://github.com/frankcoste/RedLang/wiki/Code-Examples) - Programas completos
[Sintaxis](https://github.com/frankcoste/RedLang/wiki/Syntax-Reference) - Referencia completa


❓ ¿Tu pregunta no está aquí?

Busca en [Issues cerrados](https://github.com/tu-usuario/redlang/issues?q=is%3Aissue+is%3Aclosed)
Pregunta en [Discussions](https://github.com/tu-usuario/redlang/discussions)
Abre un [nuevo Issue](https://github.com/tu-usuario/redlang/issues/new)


Última actualización: Octubre 2025

