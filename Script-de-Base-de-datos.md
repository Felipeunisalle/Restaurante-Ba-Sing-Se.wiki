# Script de Base de datos Ba Sing Se
Create DATABASE BaSingSe;
 USE BaSingSe;
 Create table Clientes
 ( 
IdCliente INT NOT NULL,
 TipodeDocumento Varchar(50) NOT NULL,
 NombreCliente Varchar(150)NOT NULL, 
Direccion Varchar(150)NOT NULL, 
Telefono Numeric(10,0) NOT NULL, 
PRIMARY KEY (IdCliente),
foreign key (IdEmpleado) References Empleados (IdEmpleados),
foreign key (IdFactura) References Factura (IdFactura)

 );
 CREATE TABLE Factura
 ( 
IdFactura INT NOT NULL, 
Fecha datetime NOT NULL, 
CantidadDeProducto int NOT NULL, 
CostoPorProducto double,
CostoTotal double NOT NULL,
PRIMARY KEY (IdFactura),
foreign key (IdPlato) References Plato (IdPlato)
);
 CREATE TABLE Platos
( 
IdPlato Varchar(100) NOT NULL,
NombrePlato Varchar(100) NOT NULL,
 TipoDeProducto Varchar(100) NOT NULL,
 Precio double NOT NULL,
PRIMARY KEY(IdPlato),
foreign key (IdMateriaPrima) References Inventario (IdMateriaPrima),
foreign key (IdRegion) References Categoria (IdRegion)
); 
CREATE TABLE Categoria
 ( 
Region Varchar(100) NOT NULL , 
Pais Varchar(100) NOT NULL ,
 Promocion Decimal (20.3),
 Descuento Decimal (20.3),
PRIMARY KEY (Region)
);
CREATE TABLE Inventario
 (
 IdMateriaPrima INT NOT NULL,
 Lote Varchar(100) NOT NULL,
 FechaDeIngreso datetime NOT NULL,
 Cantidad Varchar(50) NOT NULL, 
PrecioCompra double NOT NULL, 
IdProveedor Varchar(100) NOT NULL, 
FechaDeVencimeinto date NOT NULL,
PRIMARY KEY(IdMateriaPrima)
);
CREATE TABLE InventarioDeProveedor
(
IdInventarioDeProveedor INT ,
PRIMARY KEY (IdInventarioDeProveedor),
foreign key (IdMateriaPrima) References Inventario (IdMateriaPrima),
foreign key (IdProveedores) References Proveedores (IdProveedores)

);
CREATE TABLE Proveedores
 (
IdProveedores Varchar(100) NOT NULL, 
NombreProveedor Varchar(100) NOT NULL,
 TipoDeProveedor Varchar(100) NOT NULL,
 TelefonoProveedor Numeric (50.0) NOT NULL,
 DireccionProveedor Varchar(150) NOT NULL, 
Flete Double,
LeadTime date NOT NULL,
PRIMARY KEY (IdProveedores)
)