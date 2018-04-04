# A continuación se muestra la solución al entregablle de problema Comprador

```
CREATE TABLE comprador
  (
    id_comprador INTEGER PRIMARY KEY,
    nombre       VARCHAR2(40),
    monto FLOAT
  );
CREATE sequence sec_comprador start with 1 increment BY 1 nomaxvalue;
CREATE OR REPLACE PROCEDURE guardar_comprador
  (
    my_id OUT INTEGER,
    my_nombre IN VARCHAR2,
    my_monto  IN FLOAT
  )
AS
BEGIN
  SELECT sec_comprador.nextval INTO my_id FROM dual;
  INSERT INTO comprador VALUES
    (my_id, my_nombre, my_monto
    );
END;
/
CREATE TABLE respaldo_comprador
  (
    id_comprador INTEGER PRIMARY KEY,
    nombre       VARCHAR2(40),
    monto FLOAT
  );
CREATE OR REPLACE TRIGGER disp_compra before
  INSERT ON comprador FOR EACH row DECLARE CURSOR curro IS
  SELECT * FROM comprador;
  valor INTEGER;
  BEGIN
    SELECT COUNT(*) INTO valor FROM comprador;
    IF valor >= 3 THEN
      FOR rec IN curro
      LOOP
        INSERT
        INTO respaldo_comprador VALUES
          (
            rec.id_comprador,
            rec.nombre,
            rec.monto
          );
      END LOOP;
      DELETE FROM comprador;
      dbms_output.put_line('valor de registros'||valor);
    END IF;
  END;
  /
  SET serveroutput ON;
  DECLARE
    valor INTEGER;
  BEGIN
    guardar_comprador(valor, 'pedro',2500);
  END;
  /
  SELECT * FROM comprador;
  SELECT * FROM respaldo_comprador;
```

