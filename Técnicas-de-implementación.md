# Patrones de Diseño

La implementación de variabilidad a través de patrones de diseño se realiza mediante archivos de configuración que contienen constantes de construcción del sistema, ya sea en tiempo de compilación o en tiempo de ejecución.

Nuestra propuesta de uso de patrones de diseño se basa en deshabilitar o habilitar los módulos en tiempo de ejecución que cambian de acuerdo a la versión del producto a través de un archivo de configuración que contendrá la información necesaria para realizar la variabilidad de las versiones.

# Preprocesadores

Como segunda propuesta proponemos el uso de preprocesadores que permitan realizar cambios en tiempo de compilación y entreguen las versiones adecuadas a nuestros clientes.

# Mixto

También podemos implementar las dos técnicas anteriores juntas, lo que permite eliminar las limitaciones y posibles fallos que pueda tener cada herramienta individualmente.