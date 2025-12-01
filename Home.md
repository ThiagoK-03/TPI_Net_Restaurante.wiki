Welcome to the TPI_Net_Restaurante wiki!

# Requerimientos Funcionales

* **(Hecho)** Tiene que incluir autenticación, esto es, un login que controle que solo puedan ingresar al sistema usuarios existentes.
* **(Hecho)** Tiene que contener al menos dos tipos de usuario y cada uno de esos tipos de usuario tiene que tener acceso a un grupo de funcionalidades y a otras no, o sea, tiene que haber autorización por tipo de usuario. Por ejemplo, si usan el ejemplo del sistema de gestión académica seguramente tengan usuarios que son alumnos y usuarios que son profesores.
* **(Hecho)** Tiene que tener como mínimo 6 ABMs. 
* **(Hecho)** Uno de los ABM tiene que incluir una búsqueda con filtros.
* **(Hecho)** Tiene que tener como mínimo 2 Reportes y uno de los reportes tiene que incluir un gráfico.

# Requerimientos Técnicos

* **(Hecho on Desktop)** Tiene que funcionar para Desktop (o Mobile) y para Web.
* **(Hecho)** Para el acceso a datos es necesario usar ADO.NET al menos una vez. Para el resto puede usarse Entity Framework.
* **(Hecho - revisar)** Tiene que tener validaciones a nivel UI y a nivel Modelo de Dominio o Lógica de Negocios.


# Arquitectura

El sistema, como mínimo, tiene que dividir las responsabilidades en los siguientes componentes:

* **(Hecho)** UI Desktop
* **(Hecho)** UI Web
* **(Hecho)** Servicios
* **(Hecho)** Modelo de Domínio o Lógica de Negócios
* **(Hecho)** Acceso a Datos
