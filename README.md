# HML_gestion_pedidos

```mermaid
classDiagram
    direction LR

    class Cliente {
        - int id
        - String nombre
        - String email
        + realizarPedido() Pedido
        + getPedidos() List~Pedido~
    }

    class Pedido {
        - int id
        - LocalDate fecha
        - EstadoPedido estado
        + calcularTotal() double
        + agregarLinea(lp LineaPedido) void
        + getLineas() List~LineaPedido~
    }

    class LineaPedido {
        - int id
        - int cantidad
        + getSubtotal() double
        + getProducto() Producto
    }

    class Producto {
        - int id
        - String nombre
        - double precio
        + getNombre() String
        + getPrecio() double
    }

    class EstadoPedido {
        <<enumeration>>
        PENDIENTE
        ENTREGADO
    }

    Cliente "1" --> "0..*" Pedido : realiza
    Pedido "1" *-- "1..*" LineaPedido : compuesta por
    LineaPedido "1..*" --> "1" Producto : contiene
    Pedido ..> EstadoPedido : usa
```
