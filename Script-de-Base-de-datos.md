DROP DATABASE BaSingSe;
CREATE database BaSingSe;
USE BaSingSe;

CREATE TABLE Categoria
(
IdCategoria Int NOT NULL auto_increment,
Pais Varchar(100) NOT NULL,
Promocion VARCHAR(200),
Descuento Decimal (20.3),
PRIMARY KEY (IdCategoria)
);

Create table Cliente
(
IdCliente INT NOT NULL auto_increment,
TipodeDocumento Varchar(50) NOT NULL,
NombreCliente Varchar(150)NOT NULL,
Direccion Varchar(150)NOT NULL,
Telefono Numeric(10,0) NOT NULL,
PRIMARY KEY (IdCliente)
);

CREATE TABLE Inventario
(
IdInventario INT NOT NULL auto_increment,
Lote Varchar(100) NOT NULL,
FechaDeIngreso datetime NOT NULL,
Cantidad Varchar(50) NOT NULL,
PrecioCompra double NOT NULL,
FechaDeVencimiento date NOT NULL,
PRIMARY KEY (IdInventario)
);

CREATE TABLE Proveedores
(
IdProveedores int NOT NULL auto_increment,
NombreProveedor Varchar(100) NOT NULL,
TelefonoProveedor Numeric (50.0) NOT NULL,
DireccionProveedor Varchar(150) NOT NULL,
Flete Double,
PRIMARY KEY (IdProveedores)
);

Create Table TipoProducto
(
IdTipoProducto int NOT NULL auto_increment ,
Descripcion varchar(100),
Primary Key (IdTipoProducto)
);

CREATE TABLE InventarioDeProveedor
(
IdInventarioDeProveedor INT auto_increment,
PRIMARY KEY (IdInventarioDeProveedor),
IdInventario INT NOT NULL,
IdProveedores INT NOT NULL,
foreign key (IdInventario) References Inventario(IdInventario),
foreign key (IdProveedores) References Proveedores(IdProveedores)
);

CREATE TABLE Plato
(
IdPlato int NOT NULL auto_increment,
NombrePlato Varchar(100) NOT NULL,
Precio double NOT NULL,
IdTipoProducto INT NOT NULL,
IdInventario INT NOT NULL,
PRIMARY KEY(IdPlato),
foreign key (IdTipoProducto) References TipoProducto (IdTipoProducto),
foreign key (IdInventario) References Inventario (IdInventario)
);

CREATE TABLE Factura
(
IdFactura INT NOT NULL auto_increment,
Fecha datetime NOT NULL,
CantidadDeProducto int NOT NULL,
CostoPorProducto double,
CostoTotal double NOT NULL,
IdPlato Int not null,
PRIMARY KEY (IdFactura),
foreign key (IdPlato) References Plato (IdPlato)
);

SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE Categoria;
TRUNCATE Inventario;
SET FOREIGN_KEY_CHECKS = 1;

Insert Into Categoria
(
Pais,
Promocion,
Descuento
)
select 'Japon', '2x1 en bebidas', 0.15 union all
select 'china', '2x1 en postres', 0.2 union all
select 'Taiwan', '(0)', 0.05 union all
select 'Vietnam', '(0)', 0.1 union all
select 'Korea', 'pague 3 lleve 4 platos', 0 union all
select 'Japon', '(0)', 0 union all
select 'china', '(0)', 0.5 union all
select 'Taiwán', 'pague 2 lleve 3 postres', 0.1 union all
select 'Vietnam', '2x1 en platos', 0 union all
select 'Korea', '(0)', 0;
select*from categoria;

Insert into Cliente
(
TipodeDocumento,
NombreCliente,
Direccion,
Telefono
)
SELECT 'Cedula de Ciudadania', 'Jose Fernado Perez Diaz', 'Cll 9 a #2-15', '3208754654' UNION ALL
SELECT 'Cedula de Ciudadania', 'Juan felipe Diaz Cardenas', 'Cll 10 a #2-15', '3208754698' UNION ALL
SELECT 'Tarjeta de Identidad', 'Alejandro Cortes Moncada', 'Cll 15 a #2-15 sur', '3458764845' UNION ALL
SELECT 'Cedula de Extranjeria', 'Ignacio Monacada Cristrancho', 'Crr 9 a #25-39', '3257894841' UNION ALL
SELECT 'Pasaporte', 'Bernart Alezander Gauss', 'Cll 80 a #2-15 norte','3257896691' UNION ALL
select 'Pasaporte', 'Luisa Fernanda Hernandez Forero', 'calle 15# 25-08', 3208754698 union all
select 'Tarjeta de Identidad', 'Laura Daniela Pardo Pardo', 'calle 7 a# 12-29', 3214569875 union all
select 'Cedula de Ciudadania', 'Andres Felipe Rodriguez Ospina', 'cra 13 # 22c-15', 3458765879 union all
select 'Cedula de Ciudadania', 'Maria Guzman Gutierrez', 'cra 13 # 23b-22', 3698742887 union all
select 'Cedula de Extranjeria', 'Alejandro Gonzalez Mahecha  ', 'cra 9 # 20-48',3257896541;
select*from cliente;

INSERT INTO Inventario(IdInventario, Lote, FechaDeIngreso, Cantidad, PrecioCompra, FechaDeVencimiento)
Select '1','1', '2023/02/20 08:20:00', '5', '4000000', '2025/07/20' UNION ALL
Select '2','1', '2023/02/20/08/24/00', '8', '1000000' , '2028/06/23' UNION ALL
Select '3','3', '2023/02/21' ,'5', '1540000','2023/08/30' UNION ALL
Select '4','3', '2023/02/21' ,'6', '154000','2023/08/30' UNION ALL
Select '5','5', '2023/02/22' ,'7', '3450000','2023/08/30' UNION ALL
Select '6','7', '2023/02/23' ,'4', '4000000','2023/08/30' UNION ALL
Select '7','9', '2023/02/23' ,'5', '2456000','2023/08/30' UNION ALL
Select '8','5', '2023/02/26' ,'1', '90000','2023/08/30' UNION ALL
Select '9','2', '2023/02/26' ,'8', '1234500','2023/08/30' UNION ALL
Select '10','1', '2023/02/28' ,'4', '1456880','2023/08/30';
select*from inventario;

INSERT INTO Proveedores (IdProveedores,NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('1','JUMBO', 6018006969, 'CL 9A #37-24 ESTE', 2643702);
INSERT INTO Proveedores (IdProveedores, NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('2','MERCACENTRO', 6016706960, 'CRA 3A #09-87 SUR', 9730022);
INSERT INTO Proveedores (IdProveedores, NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('3','DISPENSA', 3176529076, 'CL 85 #209-78 ', 2764516);
INSERT INTO Proveedores (IdProveedores, NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('4','DONCHUCHO', 3022765765, 'AC 89 #78-09 ', 12756732);
INSERT INTO Proveedores (IdProveedores, NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('5','SUPERFRUVER', 6089790021, 'AK 56 #78-56 ', 22778901);
INSERT INTO Proveedores (IdProveedores, NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('6','TUTTIFRUIT', 6012676538, 'AC 67 #45-67 ESTE', 6789561);
INSERT INTO Proveedores (IdProveedores, NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('7','CARNICERIADONJULIO', 3165255780, 'CL 6B #12-12 ESTE', 7034469);
INSERT INTO Proveedores (IdProveedores, NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('8','ANDRESRES', 6024267765, 'AK 3A #57-11', 903456);
INSERT INTO Proveedores (IdProveedores, NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('9','NAALCO', 3125676890, 'CRA 6C #56-01 SUR', 867901);
INSERT INTO Proveedores (IdProveedores, NombreProveedor, TelefonoProveedor, DireccionProveedor, Flete) values ('10','DISPENSA', 6035273658, 'CRA 8A #11-56', 26703465);
select*from proveedores;

insert into TipoProducto
(
IdTipoProducto,
Descripcion
)
SELECT '1', 'Plato Fuerte' UNION ALL
SELECT '2','Entrada' UNION ALL
SELECT '3','Bebida' UNION ALL
SELECT '4', 'Postre´';
SELECT*FROM TipoProducto;

insert into plato (
IdPlato,
NombrePlato,
Precio,
IdTipoProducto,
IdInventario
)
select '1','Chop suey', '38999','1','2' union all
select '2','Chow mein', '34999','1','3' union all
select '3','Sushi','39999','1','5' union all
select '4','Ramen','29800','1','8' union all
select '5','Chuletas de pollo frito','35950','1','9' union all
select '6','Tortilla de ostras','40530','1','10' union all
select '7','Bo Bia Los rollitos de primavera vietnamitas','68011','1','7' union all
select '8','ún Cha Una sopa reconfortante','63000','1','1' union all
select '9','Kimchi','59900','1','6' union all
select '10','Bibimbap','47000','1','4' union all
select '11', 'Ramen', '12000', '2','5' union all
select '12', 'RUOU', '15000','3','8';

Insert into Factura(
Fecha ,
CantidadDeProducto ,
CostoPorProducto ,
CostoTotal,
IdPlato
)
SELECT '2023/2/15/13/03/00', '5', '35900','179500','4' UNION ALL
SELECT '2023/2/15/13/45/06', '10', '45900','459000','2' UNION ALL
SELECT '2023/2/15/14/45/06', '10', '15900','159000','6' UNION ALL
SELECT '2023/2/16/12/45/45', '5', '45900','229500','8' UNION ALL
SELECT '2023/2/15/13/45/06', '2', '54500','109000','9' UNION ALL
SELECT '2023/2/17/17/35/26', '20', '55900','559000','1' UNION ALL
SELECT '2023/2/18/20/45/15', '15', '55900','238500','12' UNION ALL
SELECT '2023/2/18/22/55/06', '7', '45900','321300','12' UNION ALL
SELECT '2023/2/22/13/45/06', '1', '45900','45900','2' UNION ALL
SELECT '2023/2/22/15/55/06', '10', '45900','459000','6';
select * from factura;

Insert into Inventario de proveedor
(
IdProveedor,
IdInventario
)
select '1','3' union all
