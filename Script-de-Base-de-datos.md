# Script de Base de datos Ba Sing Se
Create DATABASE BaSingSe;
USE BaSingSe;
Create table Cliente
(
IdCliente int PRIMARY KEY,
TipodeDocumento Varchar(50),
NombreCliente Varchar(150),
Direccion Varchar(150),
Telefono Varchar(50),
IdEmpleado Varchar(100)
);
create Table Factura
(
IdFactura iNT PRIMARY KEY,
Fecha datetime,
CantidaddeProducto int,
CostoPorProduccion double,
CostoTotal double
);
create Table Platos
(
IdPlato Varchar(100) PRIMARY KEY,
NombrePlato Varchar(100),
TipoDeProducto Varchar(100),
Precio double
);
create Table Categoria
(
Region Varchar(100) PRIMARY KEY,
Pais Varchar(100),
Promocion Decimal (20),
Descuento Decimal (20)
);

create Table Inventario
(
IdInventario INT PRIMARY KEY,
IdMateriaPrima Varchar(100) ,
Lote Varchar(100),
FechaDeIngreso datetime,
Cantidad Varchar(50),
PrecioCompra double,
IdProveedor Varchar(100),
FechaDeVencimeinto date
);

create Table Proveedores
(
IdProveedores Varchar(100) PRIMARY KEY,
NombreProveedor Varchar(100),
TipoDeProveedor Varchar(100),
TelefonoProveedor Numeric (50),
DireccionProveedor Varchar(150),
Flete Double,
LeadTime date
)
