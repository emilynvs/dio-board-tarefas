## 1. Pré-requisitos

- Java 17 JDK instalado
- Maven instalado
- MySQL instalado (ou XAMPP/WAMP)
- IntelliJ IDEA ou outra IDE Java
- Git

---

## 2. Clonar o projeto

```bash
git clone <URL_DO_REPOSITORIO>
cd dio-board-tarefas
```
## 3. Criando o banco
Abra o cmd e siga esse caminho:

> cd C:\Program Files\MySQL\MySQL Server 8.0\bin

digite:

> .\mysql.exe -u root -p

Digite a senha do root quando solicitado.

No prompt do MySQL (mysql>), execute linha a linha:
-- Criar banco de dados
> CREATE DATABASE board_db;

-- Criar usuário do projeto
> CREATE USER 'board'@'localhost' IDENTIFIED BY 'board123';

-- Dar todas as permissões
> GRANT ALL PRIVILEGES ON board_db.* TO 'board'@'localhost';

> FLUSH PRIVILEGES;

> Você pode alterar board123 para outra senha, mas precisa atualizar ConnectionConfig.java.


