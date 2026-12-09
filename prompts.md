### PROMPTS PARA EL RESPONSIVE

#### OBJETIVO:
El objeitivo del prompt fue para realizar la página responsive y se podiera visualizar tanto desde el mobile, tablet y escritorio

#### Prompt exacto:

```
tu rol es un desarrollador front- end principiante el cual tiene que realizar una página estática con solo html y css y se requiere que la página sea felexible con los tamaños de mobile, tablet y escritorio. cuentas ya con una estructura html y css en modo escritorio, solo necesitas convertir el estilo en  mobile-first  y luego pasar a tablet y escritorio. 
Este es el css que se ha hecho con vista escritorio:
:root{
    --color-bg : #0D121C;
    --color-surface : #1C2333;
    --color-footer : #1E293B;
    --color-accent : #D6F98A;
    --color-text : #FFFFFF ;
    --color-muted : #8A93A6;
    --color-on-accent : #0D121C;
    --color-error : #FF6B6B;
    --border-radius : 999px;
    --tarjeta-radius : 24px;
}

*{
    background-color: var(--color-bg);
    color: var(--color-text);
}



.navegacion{
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.navegacion nav ul{
    display: flex;
    list-style: none;
}

.navegacion nav li{
    text-decoration: none;
}

.navegacion nav li a{
    text-decoration: none;
    justify-content: space-around;
    margin-right: 20px;
}

.navegacion nav li :hover{
    color: var(--color-accent);
}

#hero{
    display: flex;
    justify-content: center;
    height: 50vh;
    align-items: center;
}

.hero h1{
    color: var(--color-accent);
}

.hero p{
    color: var(--color-muted);
}



.hero input{
    height: 35px;
    border: none;
    border-radius: var(--border-radius);
    width: 50%;
    padding: 5px;
    color: var(--color-muted);
}

.hero form{
    border: 1px solid var(--color-accent);
    border-radius: var(--border-radius);
    display: flex;
    justify-content: space-between;
}

.hero button{
    height: 45px;
    border: 1px solid var(--color-accent);
    background-color: var(--color-accent);
    color: var(--color-on-accent);
    border-radius: var(--border-radius);
    align-items: center;
}

.hero button:hover{
    color: var(--color-accent);
    background-color: var(--color-bg);
    cursor: pointer;
}

.about{
    display: flex;
    justify-content: space-around;
    align-items: center;
    height: 100vh;
}

.about .imagen img{
    width: 700px;
    border-radius: var(--tarjeta-radius);
}

.about .about-info{
    width: 30%;
}
.about .about-info span{
    border-radius: var(--border-radius);
    background-color:#8a93a642;
    color: var(--color-accent);
    padding: 8px;
}

.about .about-info h2{
    font-size: 30px;
}

.about .about-info p{
    color: var(--color-muted);

}

.about .about-info button{
    height: 40px;
    border: 1px solid var(--color-accent);
    background-color: var(--color-accent);
    border-radius: var(--border-radius);
    width: 30%;
    margin-top: 20px;
}

.about-info button a{
    text-decoration: none;
    background-color: var(--color-accent);
    color: var(--color-on-accent);
}

.services{
    display: flex;
    height: 50vh;
    justify-content: space-around;
}

.services .service-info span{
    border-radius: var(--border-radius);
    background-color:#8a93a642;
    color: var(--color-accent);
    padding: 8px;

}

.services .service-info p{
    color: var(--color-muted);

}

.services h4{
    font-weight:bold;

}

.services p{
    color: var(--color-muted);
}

.faq{
    display: flex;
    justify-content: space-around;
    height: 50vh;
}

.faq .preguntas .pregunta{
    height: 60px;
    border-top: 1px solid var(--color-muted);
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.pregunta button{
    width: 20px;
    height: 20px;
    border-radius: var(--border-radius);
    border: none;
    background-color: var(--color-accent);
    color: var(--color-on-accent);
}

.pregunta button svg{
    background-color: var(--color-accent);
    border-radius: var(--border-radius);
}

.faq .boletin h2{
    font-size: 30px;
} 

.boletin p{
    color: var(--color-muted);
}

.boletin form{
    border: 1px solid var(--color-accent);
    height: 40px;
    border-radius: var(--border-radius);
    display: flex;
    justify-content: space-between;
}

.boletin form input{
    width: 70%;
    border: none;
    border-radius: var(--border-radius);
    padding: 10px;
    color: var(--color-muted);
}

.boletin form button{
    border: none;
    border-radius: var(--border-radius);
    background-color: var(--color-accent);
    color: var(--color-on-accent);
}

#testimonials{
    height: 50vh;

}

.testimonios{
    padding: 30px;
}

.testimonios_2{
    display: flex;
    justify-content: space-between;
}

.testimonios span{
    border-radius: var(--border-radius);
    background-color:#8a93a642;
    color: var(--color-accent);
    padding: 8px;
}

.testimonios h3{
    font-size: 30px;
}

.testimonios .atras{
    width: 40px;
    height: 40px;
    border-radius: var(--border-radius);
    border: none;
    background-color: var(--color-muted);
}

.testimonios .atras svg{
    background-color: var(--color-muted);
    color: var(--color-muted);
    border-radius: var(--border-radius);
}

.testimonios .siguiente{
    width: 40px;
    height: 40px;
    border-radius: var(--border-radius);
    border: none;
    background-color: var(--color-accent);
}

.testimonios .siguiente svg{
    background-color: var(--color-accent);
    color: var(--color-on-accent);
    border-radius: var(--border-radius);
}

.clientes{
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: auto;
    gap: 10PX;
    margin-left: 30px;
}

.clientes .cliente{
    border: 1px solid var(--color-accent);
    padding: 10px;
    border-radius: var(--tarjeta-radius);
    width: 300px;
}

.cliente .informacion{
    display: flex;
    justify-content: space-around;
    justify-content: flex-start;
    align-items: center;
}

.cliente .informacion img{
    width: 50px;
    height: 50px;
    border-radius: var(--tarjeta-radius);
    margin-right: 20px;
}

.footer{
    display: flex;
    margin-top: 30px;
    justify-content: space-around;
}

.footer button{
    border: none;
    background-color: var(--color-accent);
    border-radius: var(--border-radius);

}

.footer button a{
    text-decoration: none;
    background-color: var(--color-accent);
    color: var(--color-on-accent);
}

.enlaces nav li{
    text-decoration: none;
}

```

#### técnica aplicada:

Le puse un rol, le especifique su nivel de conocimiento, la tarea de convertir a base de los estilos ya hechos los estilos, mobiles, tablets y escritorio

#### Resume:

¡Perfecto! Vamos a trabajar como desarrolladores frontend principiantes, conservando tu estructura CSS y utilizando únicamente HTML y CSS puro, sin frameworks ni JavaScript.

El objetivo es convertir tu diseño de escritorio en un diseño Mobile First, es decir:
1. Mobile: primero diseñamos para pantallas pequeñas.
2. Tablet: adaptamos la distribución para pantallas medianas.
3. Escritorio: finalmente ajustamos el diseño para pantallas grandes.
La idea es conservar tus colores, clases, identificadores y estilos actuales, modificando principalmente la distribución y los tamaños.
1. ¿Qué vamos a cambiar?
Actualmente tienes varias secciones con display: flex, alturas fijas y anchos en píxeles. Esto puede ocasionar problemas en dispositivos pequeños.

Estos son los principales cambios:
Elemento	Actualmente	Mobile First
Navegación	Elementos horizontales	Distribución adaptable
Hero	Contenido centrado horizontalmente	Contenido en columna
About	Imagen y texto en horizontal	Imagen y texto verticales
Services	Elementos horizontales	Una columna
FAQ	Dos columnas	Una columna
Testimonials	Tres tarjetas	Una columna
Footer	Elementos horizontales	Una columna
Imágenes	700px	100% del contenedor


2. CSS Mobile First
Te recomiendo organizar tu CSS en tres partes:
- Estilos generales y Mobile.
- Media Query para Tablet.
- Media Query para Escritorio.

#### Cambios
  
De acuerdo a los ajustes note que había dejado algunas etiqueta no tenian diseno y me toco darles el diseno requerido. 

#### ¿en qué momento la IA te dio algo incorrecto y cómo lo detectaste? 

