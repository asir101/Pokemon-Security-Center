# Pokémon Security Center (PSC)

## Descripción del sistema
Sistema integral de gestión de seguridad para centros de entrenamiento Pokémon. 
El sistema controla el acceso a áreas restringidas, protege los datos de los 
entrenadores y sus Pokémon, y monitorea en tiempo real todas las actividades 
sospechosas en las instalaciones.

## Tipo de aplicación
Aplicación web empresarial con arquitectura cliente-servidor, desarrollada para 
la gestión de seguridad en Gimnasios Pokémon y Centros de Investigación. 
Incluye panel de administración, autenticación multi-factor y sistema de 
registro de eventos.

## Riesgos de seguridad definidos
1. **Acceso no autorizado**: Entrenadores Team Rocket intentando acceder a 
   áreas restringidas
2. **Robo de datos**: Extracción de información confidencial de Pokémon 
   legendarios
3. **Ataques DDoS**: Sobrecarga del sistema durante eventos masivos como 
   la Liga Pokémon
4. **Inyección SQL**: Manipulación maliciosa de bases de datos de Pokémon
5. **Cross-Site Scripting (XSS)**: Inyección de scripts en el panel de 
   seguimiento de Pokémon
6. **Man-in-the-Middle**: Interceptación de comunicaciones entre centros 
   Pokémon

## Actualización del Sistema (v2.0)
El sistema ha sido mejorado con nuevas medidas de hardening y protección 
contra ataques del Team Rocket. Ahora incluye autenticación biométrica
de líderes de gimnasio y cifrado cuántico para Pokémon legendarios.
