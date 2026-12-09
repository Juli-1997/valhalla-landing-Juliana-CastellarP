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
-Descripción: Hazme que la tarjeta cuando esté seleccionada se vea de un color diferente a la de los demás:

El problema es que las tarjetas están ocupando demasiado ancho. Además, `min-w-full` establece un ancho mínimo, pero no limita cuánto pueden crecer según su contenido.

Para que quede como en la segunda imagen, vamos a mostrar **dos tarjetas completas y parte de una tercera**, manteniendo el desplazamiento, las flechas y el cambio de color verde, sin JavaScript ni JSON.

## **1. Modifica los&#x20;**`article`

Reemplaza las clases de los tres `article` por estas:

```
<article class="w-full sm:w-[48%] md:w-[40%] shrink-0 min-w-0 p-1.5">
```

Y organiza el contenido de cada tarjeta de esta manera:

```
<!-- Testimonio 1 -->
<article class="w-full sm:w-[48%] md:w-[40%] shrink-0 min-w-0 p-1.5">

    <div class="testimonial card-1 rounded-xl p-5 h-full">

        <!-- Imagen y datos personales -->
        <div class="flex items-center gap-3">

            <img src="./img/amelia.jpg"
                alt="Amelia Joseph"
                class="w-10 h-10 rounded-full object-cover shrink-0">

            <div>
                <h3 class="text-sm font-medium">
                    Amelia Joseph
                </h3>

                <p class="text-[10px] mt-1">
                    Chief Manager
                </p>
            </div>

        </div>

        <!-- Reseña -->
        <p class="text-[11px] leading-relaxed mt-4 whitespace-normal break-words">
            My vision came alive effortlessly. Their blend of
            casual and professional approach made the process
            a breeze. Creativity flowed, and the results were
            beyond my expectations.
        </p>

    </div>

</article>
```

Aplica la misma estructura a las otras dos tarjetas, conservando sus respectivas clases `card-2` y `card-3`.

## **2. Modifica el contenedor del carrusel**

```
<div class="w-full overflow-hidden">

    <div class="carousel-track flex w-full transition-transform duration-500 ease-in-out">

        <!-- Aquí van los tres article -->

    </div>

</div>
```

## **3. Corrige el desplazamiento en CSS**

Reemplaza las reglas anteriores relacionadas con `translateX()` y las media queries del carrusel por estas:

```
/* Desplazamiento en celulares */
#slide1:checked ~ div .carousel-track {
    transform: translateX(0);
}

#slide2:checked ~ div .carousel-track {
    transform: translateX(-100%);
}

#slide3:checked ~ div .carousel-track {
    transform: translateX(-200%);
}

/* Desplazamiento en tablets */
@media (min-width: 640px) {

    #slide2:checked ~ div .carousel-track {
        transform: translateX(-44%);
    }

    #slide3:checked ~ div .carousel-track {
        transform: translateX(-44%);
    }

}

/* Desplazamiento en computadores */
@media (min-width: 768px) {

    #slide2:checked ~ div .carousel-track {
        transform: translateX(-20%);
    }

    #slide3:checked ~ div .carousel-track {
        transform: translateX(-20%);
    }

}

/* Evitar que el texto desborde la tarjeta */
.testimonial {
    min-width: 0;
    white-space: normal;
    overflow-wrap: break-word;
    background-color: #242F3D;
    color: white;
    transition: background-color 0.5s, color 0.5s;
}

/* Tarjeta activa */
#slide1:checked ~ div .card-1,
#slide2:checked ~ div .card-2,
#slide3:checked ~ div .card-3 {
    background-color: #D6F98A;
    color: #0D121C;
}
```

## **Resultado aproximado**

## **What Our Clients Say**

[About Us — Recipes for Connection](https://images.openai.com/static-rsc-4/GWmO9gMLYEI-oKBdF6qlp4tv5fKaBsMgF_2njvabWeZwxlhVVEsFaC1PnUp7sAm1ucl_-gbu4mdo3-MuIsTHEWyInng9FiWBepW3JTnAOwsle1-VgpvHb9vurK8gpBfniRbC1Us1C39oPSvTLqiEAjUYMhe4sdoSQSrujF3tsxM?purpose=inline)

Amelia Joseph

Chief Manager

My vision came alive effortlessly. Their blend of casual and professional approach made the process a breeze.

[FPS](https://images.openai.com/static-rsc-4/JNU58Fm1Badf0iwgY2KVNxB8FVlMpsxdJCZVG3FQwGzjvPZW4itmsv6CAw7BnDiZzJh_TBJV-jlkhPM1-LQ8tbVwwHZF06y2qz1n5NMGFMm6q5qaakzCD3p_MojMDms0Zmih_tLAjUqOxhMjLHnS33uqVUP7IRxbNzuE2sEvim0?purpose=inline)

Jacob Joshua

Chief Manager

I found the digital expertise I needed. Their creative-professional balance exceeded expectations.

[George Kyriakou Email & Phone Number - ContactOut](https://images.openai.com/static-rsc-4/QJ6knemCfcQCacsqcBjKR1AYA6hUoRKSwe6Wm9s-a7MxcTELgLSiP601WJ1WOAQrIJKp12XjXWU7uoSs4RNC4dqpmS5MSDUwrssIffr73VMdNaRcmo1BWx36bPjb_BcLHkWSqO2i0prz2LC1xCj3N7HaA5YzNraISBJqgyCOaK8?purpose=inline)

Daniel Wilson

Chief Manager

Creativity meets strategy. An excellent experience with a professional and dedicated team.

## **Lo más importante del cambio**

| Clase               | Función                                       |
| ------------------- | --------------------------------------------- |
| `w-full`            | Una tarjeta completa en celulares.            |
| `sm:w-[48%]`        | Tarjetas más pequeñas en tablets.             |
| `md:w-[40%]`        | Dos tarjetas completas y parte de la tercera. |
| `min-w-0`           | Evita que la tarjeta crezca por su contenido. |
| `shrink-0`          | Evita que Flexbox comprima las tarjetas.      |
| `whitespace-normal` | Permite que la reseña ocupe varias líneas.    |
| `break-words`       | Evita que el texto sobresalga.                |
| `h-full`            | Mantiene las tarjetas a la misma altura.      |

**No necesitas modificar las flechas, los inputs ni los indicadores anteriores.** Ten en cuenta que, al disponer únicamente de tres testimonios, el segundo y el tercer estado comparten la posición final en escritorio para evitar que aparezcan espacios vacíos, aunque el color verde seguirá cambiando de tarjeta.


--Se equivocó ya que se ven de todos de un mismo color