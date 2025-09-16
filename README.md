# empleados-crud
CREATE TABLE empleados (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50),
    puesto VARCHAR(50),
    salario DECIMAL(10,2)
);

-- Insertar datos
INSERT INTO empleados (nombre, puesto, salario)
VALUES ('Carlos Pérez', 'Programador Junior', 600);

-- Consultar empleados
SELECT * FROM empleados;

-- Filtrar por salario mayor a 500
SELECT nombre, salario FROM empleados WHERE salario > 500;
