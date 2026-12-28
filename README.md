# Hibernate en Eclipse

Mi primer proyecto con Hibernate, que relaciona las tablas de MySQL con objetos de Java. Es una práctica de Acceso a Datos, de 2.º de DAM (enero de 2024).

## Qué tiene

| Fichero | Para qué sirve |
| --- | --- |
| `Clientes.java`, `Productos.java`, `ProductosId.java` | Las clases que Hibernate Tools creó a partir de las tablas |
| `*.hbm.xml` | La relación entre cada clase y su tabla |
| `hibernate.cfg.xml` | La conexión con MySQL |
| `HibernateEnterprise.java` | El alta de un producto, dentro de una transacción que se deshace si algo falla |
| `UseHibernateEnterprise.java` | El programa principal |
| `hibernate/`, `mysql-connector-j-8.0.33.jar` | Las librerías de Hibernate y el conector de MySQL |
| `empresa.sql` | Una copia de la base de datos |

El código y las librerías están en `ejemploHibernate/src/main/java/dam2/ejemploHibernate`.

## Cómo abrirlo

1. Crea en MySQL una base de datos llamada `empresa` e importa `empresa.sql`.
2. Pon tu usuario y tu contraseña en `hibernate.cfg.xml`.
3. Abre la carpeta `ejemploHibernate` en Eclipse como proyecto de Maven.

## Qué le falta

Hibernate busca `hibernate.cfg.xml` en la raíz del código y aquí está dentro de un paquete, así que el alta no llega a la base de datos. En la práctica siguiente, [HQL-Hibernate_JAMR](https://github.com/Juaanmr/HQL-Hibernate_JAMR), ya está en su sitio y se añaden las búsquedas.
