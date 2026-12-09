### **Prompts**

# **Prompt 1**
-Descripción: Me vas a hacer una especie de cuadro, cuando le de click  al icono "+" salga una información que te voy a poner en ingles. ojo solo abre el espacio necesario para que se vea el contenido del cuadrito. que no se expanda demasiado, ya que al abrirse el contenido puede dezplazar lo que está debado de la tarjeta.

-Respuesta:
Eso se conoce como un **acordeón (Accordion)**. Puedes hacerlo únicamente con HTML y Tailwind CSS, utilizando las etiquetas `<details>` y `<summary>`, sin necesidad de JavaScript.

El contenido ocupará solamente el espacio necesario para mostrar la respuesta, y el icono `+` cambiará a `−` cuando se abra.

### **Vista previa interactiva**

How do I sign up for the project?

What things should I prepare before starting?

Does my company need help with marketing advice?

### **Código HTML con Tailwind**

```
<!-- Preguntas frecuentes -->
<section class="w-full max-w-[600px]">

    <!-- Pregunta 1 -->
    <details class="group border-t border-white/10 py-3">

        <summary class="flex justify-between items-center cursor-pointer list-none text-white text-xs">

            How do I sign up for the project?

            <span class="flex items-center justify-center w-4 h-4 shrink-0 rounded-full bg-[#D6F98A] text-[#0D121C] font-bold">
                <span class="group-open:hidden">+</span>
                <span class="hidden group-open:inline">+</span>
            </span>

        </summary>

        <p class="text-[#8A93A6] text-[11px] leading-relaxed mt-2 pr-6">
            You can sign up by entering your email address
            and completing the registration form.
        </p>

    </details>

    <!-- Pregunta 2 -->
    <details class="group border-t border-white/10 py-3">

        <summary class="flex justify-between items-center cursor-pointer list-none text-white text-xs">

            What things should I prepare before starting?

            <span class="flex items-center justify-center w-4 h-4 shrink-0 rounded-full bg-[#D6F98A] text-[#0D121C] font-bold">
                <span class="group-open:hidden">+</span>
                <span class="hidden group-open:inline">+</span>
            </span>

        </summary>

        <p class="text-[#8A93A6] text-[11px] leading-relaxed mt-2 pr-6">
            Prepare your business goals, project requirements,
            and any relevant information.
        </p>

    </details>

    <!-- Pregunta 3 -->
    <details class="group border-y border-white/10 py-3">

        <summary class="flex justify-between items-center cursor-pointer list-none text-white text-xs">

            Does my company need help with marketing advice?

            <span class="flex items-center justify-center w-4 h-4 shrink-0 rounded-full bg-[#D6F98A] text-[#0D121C] font-bold">
                <span class="group-open:hidden">+</span>
                <span class="hidden group-open:inline">+</span>
            </span>

        </summary>

        <p class="text-[#8A93A6] text-[11px] leading-relaxed mt-2 pr-6">
            Our team can help you develop marketing
            strategies to grow your business.
        </p>

    </details>

</section>
```

### **¿Cómo funciona?**

- `details`: permite abrir y cerrar el contenido de forma nativa.
- `summary`: contiene la pregunta sobre la que puedes hacer clic.
- `group-open:hidden`: oculta el símbolo `+` al abrir la respuesta.
- `group-open:inline`: muestra el símbolo `−`.
- `py-3`: mantiene un espaciado vertical reducido.
- `border-white/10`: crea las líneas divisorias semitransparentes.

### **Permitir solamente una pregunta abierta a la vez**

Para evitar que el contenido desplace demasiado las secciones inferiores, te recomiendo agregar `name="faq"` a las tres etiquetas `details`.

```
<details name="faq" class="group border-t border-white/10 py-3">
```

De esta manera, cuando abras una pregunta, la anterior se cerrará automáticamente en los navegadores compatibles.

**No utilicé alturas fijas ni mínimas**, por lo que cada respuesta ocupará únicamente el espacio que necesite su texto. Las respuestas en inglés son provisionales; puedes reemplazarlas directamente dentro de las etiquetas `<p>` por las que me vas a proporcionar.

## **Prompt 2**
