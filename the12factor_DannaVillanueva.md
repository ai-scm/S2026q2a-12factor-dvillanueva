# The Twelve-Factor App

## Factores seleccionados

1. Config 
2. Backing Services 
3. Build, Release, Run 
4. Processes 

## Justificación

Debido a que los proyectos están enfocados en la nube, la automatización de procesos y la entrega eficiente de resultados, estos factores resultan los más relevantes.

**Config** porque en este tipo de proyectos siempre hay información que cambia dependiendo del entorno, como credenciales, conexiones a bases de datos o claves de servicios de IA. La idea es que esa información no esté dentro del código, sino separada, para que el sistema sea más seguro y flexible, y pueda funcionar en distintos ambientes sin modificaciones.

**Backing Services** porque en estos proyectos no se construyen todos los servicios desde cero, sino que se integran servicios externos como bases de datos, APIs o herramientas de inteligencia artificial. Este principio permite tratarlos como recursos independientes, lo que hace que la aplicación sea más modular y fácil de escalar o cambiar.

**Build, Release, Run** como se enfoca en organizar el proceso de despliegue de la aplicación en etapas claras. Esto es clave porque en un entorno de nube y automatización, se necesita poder entregar cambios de forma rápida, pero controlada, evitando errores entre ambientes y asegurando que todo sea consistente.

**Processes** porque permite que la aplicación se ejecute en forma de procesos independientes y sin depender de un estado fijo. Esto es muy útil en proyectos de datos o inteligencia artificial, donde se ejecutan tareas como pipelines o jobs que deben ser escalables y automatizables.
