# SGDMOVIL
### Proyecto de la asignatura Ingeniería web. Curso 2023/2024

## Integrantes del equipo
- Samuel Limones Cruz
- Gonzalo Barba Rodríguez
- Diego Buzón Pérez

## Roles del proyecto
- Scrum Master -> Samuel
- Product owner -> Samuel
- Arquitecto software -> Diego
- Analista -> Gonzalo
- Diseñador de interfaz -> Samuel
- Programador -> Diego
- Tester -> Gonzalo
- Administrador de sistemas -> Diego

## Periodicidad y ubicación de reuniones
- Presenciales los jueves en la hora de clase.
- Virtuales miércoles de 16:00 al tiempo necesario para plantear dudas y nuevas funcionalidades.

## Definición del DONE
Cuando el código esta subido a github por la persona que lo ha diseñado, este es revisado por el Tester y los demás compañeros, y esta incluido en la Documentación del Proyecto.

## Gestión del trabajo en grupo y posibles conflictos
- Gestión del grupo: Cada uno de los integrantes del proyecto tiene sus roles, a pesar de esto, todos colaboramos en cada rol.
- Gestión de los conflictos: Se solucionarán dentro de las reuniones organizadas, exponiendo los puntos de vista y buscando una posible solución que agrade a todo el mundo y sea justa.

## Herramientas a utilizar
- Java17/21
- SpringFramework6
- Vaadin24
- Eclipse
- Github
- Discord
- Mermaid

## Rúbrica de evaluación
https://docs.google.com/spreadsheets/d/1VQGEs_qNf-XY2jb1XwjVrr3ApGdyAUA6_ahjDb5SOhA


 
## Diagrama de Casos de Usos
@startuml

!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

' <<<<< this section could be stored in a separate file and reused in all other diagrams too
' it defines new default colors, different default sprites and legend 
!$COLOR_A_5 = "#7f3b08"
!$COLOR_A_4 = "#b35806"
!$COLOR_A_3 = "#e08214"
!$COLOR_A_2 = "#fdb863"
!$COLOR_A_1 = "#fee0b6"
!$COLOR_NEUTRAL = "#f7f7f7"
!$COLOR_B_1 = "#d8daeb"
!$COLOR_B_2 = "#b2abd2"
!$COLOR_B_3 = "#8073ac"
!$COLOR_B_4 = "#542788"
!$COLOR_B_5 = "#2d004b"
!$COLOR_REL_LINE = "#8073ac"
!$COLOR_REL_TEXT = "#8073ac"

UpdateElementStyle("person", $bgColor=$COLOR_A_5, $fontColor=$COLOR_NEUTRAL, $borderColor=$COLOR_A_1, $shadowing="true", $legendText="Internal user")
UpdateElementStyle("external_person", $bgColor=$COLOR_B_5, $fontColor=$COLOR_NEUTRAL, $borderColor=$COLOR_B_1, $legendText="External user")
UpdateElementStyle("system", $bgColor=$COLOR_A_4, $fontColor=$COLOR_NEUTRAL, $borderColor=$COLOR_A_2, $sprite="robot", $legendText="Our chatbot based system")
UpdateElementStyle("external_system", $bgColor=$COLOR_B_4, $fontColor=$COLOR_NEUTRAL, $borderColor=$COLOR_B_2, $legendText="External system")
UpdateRelStyle($lineColor=$COLOR_REL_LINE, $textColor=$COLOR_REL_TEXT)
' >>>>> end of section

Person(customer, "Personal Banking Customer")
System(banking_system, "Internet Banking System")

System_Ext(mail_system, "E-mail system")
System_Ext(mainframe, "Mainframe Banking System")

Rel(customer, banking_system, "Uses")
Rel_Back(customer, mail_system, "Sends e-mails to")
Rel_Neighbor(banking_system, mail_system, "Sends e-mails")
Rel(banking_system, mainframe, "Uses")

SHOW_LEGEND()
@enduml