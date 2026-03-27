Miguel Grinberg

# 前言 (Preface)

大约 11 年前的 2012 年，我开始撰写《Flask Mega-Tutorial》。起初，它以一系列博客文章的形式在一年多的时间里发布，后来修订成了电子书和视频课程，这项工作让无数开发者迈出了进入迷人的 Web 开发世界的第一步。如果我让你猜猜这篇教程的哪一章在我的博客上访问量最高，你很可能会猜中是第一章。但你能猜出访问量第二高的章节是哪一章吗？

有趣的是，《Flask Mega-Tutorial》阅读量第二高的章节并不是第二章，而是第四章，其中包括对数据库和 SQLAlchemy 库的介绍。如果你浏览成百上千名读者在我的博客上为这一章留下的问题，你会发现它们有一个共同的主题。许多问题来自那些想要了解如何执行比我在文章中介绍的内容稍微复杂一些的操作，但自己又想不出实现方法的开发者。多年来，针对最常被问到的一些数据库问题，我撰写了独立文章，但由于这是一个极其庞大的主题，数据库相关的问题从未停止过。

你现在正在阅读的这本书就是我试图弥补许多开发者在数据库知识方面存在的巨大缺口的尝试。我将采用与《Flask Mega-Tutorial》类似的方法，带你踏上一段旅程：你将开发一个真实的项目，该项目从一开始很小，然后随着章节的推进逐渐演变并变得越来越复杂。与《Flask Mega-Tutorial》不同的是，本书的目标不是创建一个完整的 Web 应用程序，而是构建一个灵活、高效、真实的关系型数据库，连同其相关的流程和脚本，并将重点放在编写高效的查询和报告上。

因为 SQLAlchemy 是一个庞大的框架，具有非常多的选项和实现方法，你不应期望本书能教会你它的所有功能和每一个可用技巧。虽然我已经努力涵盖了各种各样的用例，但你也应该熟悉 SQLAlchemy 的官方文档，这是你可以从中获取更多思路和技术的终极参考资料。我希望在学习完本书之后，你能更好地准备去查阅官方文档并继续你的学习之旅。

在本书中，你将学习如何以一种通用的方式处理关系型数据库，这种方式适用于任何 Web 应用框架，或是与 Web 无关的其他类型应用。你甚至能够将本书中学到的知识整合到基于 `asyncio` 包的现代异步应用程序中，例如你可以使用 FastAPI 框架构建的应用。

### 你将构建什么 (What You Will Build)

在本书的帮助下你将要开发的项目的目标是，支持一家我称之为 RetroFun 的虚构老式家用电脑商店的多个运营环节。

RetroFun 销售一系列令人印象深刻的 20 世纪 80 年代和 90 年代的家用电脑。在本书中，你将学习如何为这家虚构公司构建一些数据库操作，包括：

* 维护按发布年份、制造商、原产国或 CPU 等几个属性分类的产品列表。
* 跟踪客户及其订单。
* 维护客户的星级评分和评论。
* 跟踪公司博客上发表的文章的页面浏览量。
* 生成大量简单和复杂的报告，并始终关注效率和性能。

### 先决条件 (Prerequisites)

你应该了解，这不是一本写给完全初学者的书。为了充分利用本书，你应该有一些编写 Python 代码的经验，理想情况下还应具备一些基本的关系型数据库知识。如果你已经通过我的《Flask Mega-Tutorial》或其他任何 Python 入门课程学习过如何使用数据库，那么你的水平就很合适。

我建议你不要只是阅读本书，而是要和我一起完成所有的练习。为此，你需要在一台安装了较新版本 Python 解释器的计算机上，使用你觉得顺手的文本编辑器或 IDE 来编写 Python 代码。掌握操作系统中终端或命令提示符的基本知识也会有所帮助。

### 如何使用示例代码 (How To Work With The Example Code)

我鼓励你在阅读本书时编写并尝试所有的代码示例。这些代码已经使用 SQLAlchemy 2.0 在三个主流开源数据库上进行了彻底的测试：

* SQLite
* MySQL
* PostgreSQL

只要 SQLAlchemy 支持，其他数据库也可能适用。

只要稍微做些修改，本书中的代码应该也能在 SQLAlchemy 1.4 上运行，但将书中的示例向后移植的工作留给读者自己完成。本书不考虑对 SQLAlchemy 1.3 及更旧版本的支持。

我已在一个 GitHub 仓库中发布了本书的完整源代码。除了源代码，该仓库还包含可用于填充你将要构建的数据库的数据文件。在适当的时候，你会获得有关如何使用这些数据文件的说明。

### 本书使用的约定 (Conventions Used In This Book)

本书中经常包含需要在终端会话中输入的命令。对于这些命令，`$` 将作为命令提示符显示。这是许多 Linux shell 的标准提示符，但 Microsoft Windows 用户可能看起来会有些陌生。例如：

```text
$ python hello.py
hello
```

在很多终端示例中，将要求你处于已激活的*虚拟环境*中（如果你不知道或不记得这是什么，不用担心，你很快就会知道！）。对于这些示例，提示符将显示为 `(venv) $`：

```text
(venv) $ pip install sqlalchemy
```

你还需要与 Python REPL 或交互式提示符进行交互。需要输入到 Python 解释器会话中的语句示例将使用 `>>>` 提示符，如下例所示：

```text
>>> print('hello!')
hello
```

在所有情况下，未以 `>>>` 提示符开头的行均由上方的命令打印输出，不应该由你来输入。

你在 REPL 中需要输入的许多语句都是数据库查询，它们由调用 SQLAlchemy 的 `select()` 函数，后跟通常很长的一系列方法调用组成。以下是在单行中输入这些查询时的样子：

```text
>>> q = select(select_expression).method1(expression1).method2(expression2)
```

当如上显示时，这些语句可读性非常差，所以本书使用的约定是将它们拆分成多行显示，如下所示：

```text
>>> q = (select(select_expression)
         .method1(expression1)
         .method2(expression2))
```

请注意，为了能够如上所示在句点处断开长行，Python 要求整个表达式都包含在圆括号中。在 REPL 中输入时，你可以将这些多行语句折叠成单行输入。

### 致谢 (Acknowledgements)

本书的灵感来自于我多年来从《Flask Mega-Tutorial》读者那里收到的许多问题，因此我非常感谢他们与我互动并分享他们的问题和想法。我也要感谢他们，让我意识到 Python 数据库编程是一个在技术文献或视频内容中尚未得到充分探索的领域。

写一本技术书是很难的，特别是当这本书的结构是一篇带有详细步骤、期望读者去跟着操作的教程时。虽然我在这部分内容的创作上投入了大量的关怀和注意力，以期读者在阅读各个章节时能有顺畅的体验，但我还是依赖审稿人来提醒我无意中引入的错误和不一致之处。我想在此表彰 Martin Bell、Rostislav Roznoshchik 和我的儿子 Dylan Grinberg 作为技术审稿人所做的工作。

最后，我想感谢 Mike Bayer 和 Federico Caselli。Mike 是 SQLAlchemy 和 Alembic 的创建者。他和 Federico 是目前的维护者，两人都非常热心且耐心地帮助我解答问题。他们的协助使我对 SQLAlchemy 1.4 和 2.0 版本中引入的重大变更有了更深入的理解。Mike 还友善地审阅了本书的初稿，并提出了一些有用的建议。

---

# 数据库设置 (Database Setup)

欢迎！这是一段旅程的起点，我希望它能为你提供许多新技巧，以改善你在 Python 应用程序中处理关系型数据库的方式。鉴于这是一本实操指南，第一章专门用于帮助你配置系统的数据库环境，以便你可以运行所有的示例和练习。

### 项目目录 (Project Directory)

你的首要任务是创建一个项目目录，用于存放与本书重点项目相关的文件。

打开终端或命令提示符，找到一个合适的父目录并在那里创建一个目录。然后切换进该目录。

```text
$ mkdir retrofun
$ cd retrofun
```

**注意**
"RetroFun" 是本书中数据库项目所服务的虚构公司的名称。

### Python 和 SQLAlchemy 安装 (Python and SQLAlchemy Installation)

按照 Python 项目的惯例，你应该创建一个 Python 虚拟环境，在其中安装所有的依赖项。执行此操作的命令是：

```text
$ python -m venv venv
```

`python -m venv` 部分告诉 Python 通过运行作为 Python 标准库一部分的 `venv` 模块来创建虚拟环境。命令中包含的第二个也是最后一个 `venv` 是我为该虚拟环境选择的名称。如果你偏好别的名字，欢迎使用不同的名称。

此命令完成后，你的项目将拥有一个名为 `venv` 的子目录，其中包含你专属的 Python 解释器副本。

每当你准备好开始处理该项目时，你必须告诉你的终端会话你想要使用这个虚拟环境。这个操作被称为“激活”（activating）虚拟环境。

如果你使用的是基于 UNIX 的 shell（如 bash），无论是哪种操作系统，激活命令都是：

```text
$ source venv/bin/activate
```

如果你在 Microsoft Windows 上使用命令提示符，激活命令则有所不同：

```text
$ venv\Scripts\activate
```

最后，如果你使用的是 PowerShell 终端，以下是激活命令：

```text
$ venv\Scripts\activate.ps1
```

不管你使用哪种激活命令，你的 shell 提示符应该发生变化，以表明虚拟环境已被激活。提示符应该大致如下所示：

```text
(venv) $ _
```

**注意**
虚拟环境的激活仅在发出命令的 shell 会话中有效。如果你打开了多个终端，必须为每个终端会话发出激活命令。计算机重启或重新启动后也必须再次发出激活命令。

你现在可以在虚拟环境中安装 SQLAlchemy 了：

```text
(venv) $ pip install sqlalchemy
```

本书中展示的代码需要 SQLAlchemy 2.0 或更高版本。

### 数据库选择 (Database Choices)

本书中展示的代码具有足够的通用性，可与 SQLAlchemy 支持的任何关系型数据库系统配合使用。代码示例已经过针对三个主流开源数据库的测试：

* SQLite
* MySQL
* PostgreSQL

如果你对特定数据库系统感兴趣，而它不在上述列表中，那么你应该确保 SQLAlchemy 支持它（无论是通过内置支持还是第三方集成）。

另一方面，如果你没有特别的偏好，那么我建议你从 SQLite 开始，这是迄今为止最容易设置和管理的数据库。由于代码使用了所有数据库系统中存在的通用功能，你可以在需要时随时切换到其他数据库。

你做好决定了吗？现在是时候创建一个全新的数据库供本书使用了。如果你有自己偏好的工具集来完成这项工作，欢迎使用。但如果你需要一些指导，以下章节提供了针对上述三个数据库的逐步设置说明。

### SQLite 数据库安装 (SQLite Database Installation)

SQLite 是一个 C 语言库，实现了一个小型、快速且独立的（自包含的）关系型数据库引擎。这个数据库特别有趣，因为它不需要单独的服务器进程即可运行。

SQLite 库捆绑在 Python 解释器中，因此可以在 Python 和 SQLAlchemy 中直接使用此数据库，而无需安装任何额外软件或进行任何配置。

如果你想拥有一个可以在 Python 和 SQLAlchemy 之外检查和管理 SQLite 数据库的工具，你可以从官方的 SQLite 下载页面为你所用的操作系统下载 `sqlite3` 命令行 shell。

### MySQL 数据库设置 (MySQL Database Set Up)

MySQL 是 Oracle 公司拥有的开源关系型数据库。与 SQLite 不同，该数据库包括服务器和客户端组件，两者都需要安装。

#### MySQL 服务器 (MySQL Server)

如果你可以访问已经运行的 MySQL 服务器，那么你可以直接创建一个新的数据库和数据库用户，然后跳到下面的客户端部分。本节的安装说明演示了如何使用 Docker 安装服务器以及流行的 phpMyAdmin 管理应用程序。

如果你尚未拥有 MySQL 环境的访问权限，最简单的入门方法是使用 Docker。如果你想按照以下说明安装 MySQL，请首先安装 Docker Desktop。

将以下定义复制到项目目录中名为 `docker-compose.yml` 的文件中：

```yaml
version: '3'

services:
  db:
    image: mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: changethis!
    ports:
      - "3306:3306"
    volumes:
      - db-data:/var/lib/mysql
  admin:
    image: phpmyadmin
    restart: always
    environment:
      - PMA_ARBITRARY=1
    ports:
      - 8080:80
volumes:
  db-data:
```

这份 Docker Compose 配置文件启动了一个名为 `db` 的服务，该服务运行连接到你计算机 3306 端口的 MySQL 服务器，外加一个名为 `admin` 的第二个服务，它在 8080 端口运行 phpMyAdmin。数据库的存储被配置在一个名为 `db-data` 的单独卷上，这使得可以在不丢失数据的情况下对数据库容器进行升级。

注意 `MYSQL_ROOT_PASSWORD` 这一行，它的值为 `changethis!`。这行定义了 MySQL 服务器的管理员密码。请编辑此行以设置一个你喜欢的安全密码。

将此文件保存在项目目录后，返回终端并运行以下命令来启动 MySQL 服务器：

```text
$ docker-compose up -d
```

第一次运行该命令时会花费一些时间，因为 Docker 必须从 Docker Hub 镜像库下载 MySQL 和 phpMyAdmin 容器镜像。镜像下载完成后，容器只需几秒钟便能启动，到那时 MySQL 应已部署在你的计算机上并准备好使用了。

你可以通过在 Web 浏览器的地址栏中输入 `http://localhost:8080` 来打开 phpMyAdmin 数据库管理工具。

要登录，请输入以下凭据：

* **Server:** `db`
* **Username:** `root`
* **Password:** 你在 `docker-compose.yml` 文件中输入的 root 密码

一旦访问 phpMyAdmin 界面，点击 "Databases" (数据库) 标签页。在顶部附近，你应该会看到 "Create Database" (创建数据库) 区域。

为新数据库输入一个名称，比如 `retrofun`，然后点击 "Create" (创建) 按钮。

在创建新数据库时的一个良好实践是，同时定义一个专门分配给它的用户。使用 root 数据库用户进行日常操作风险太高，因为此账户权限太大，应该仅用于重要的管理任务。

点击新数据库的 "Privileges" (权限) 标签页。在页面底部附近有一个名为 "New" (新建) 的部分，包含一个 "Add user account" (添加用户账户) 链接。点击它来创建一个新用户。

对于用户名，你可以选择任何你喜欢的名称，但我发现一个有用的命名约定是对数据库和用户使用相同的名称，所以在这种情况下应为 `retrofun`。将主机 (Host) 保留为 `%`，然后输入新用户的密码。

确认选中了 "Grant all privileges on database retrofun" (授予数据库 retrofun 的所有权限) 选项，然后向下滚动到页面底部，点击 "Go" (执行) 按钮创建该用户。该用户将拥有对该数据库的完全访问权限，但无法访问或创建其他数据库，这是遵循良好安全原则的做法。

从现在开始，你可以使用刚创建的用户登录 phpMyAdmin，这样你对数据库服务器的视图将被限制在仅管理这个特定数据库的相关内容。

如果你想停止 MySQL 服务器，你可以在拥有 `docker-compose.yml` 文件的目录中运行此命令：

```text
$ docker-compose down
```

要再次启动服务器，请像之前一样重复 `up` 命令：

```text
$ docker-compose up -d
```

按上述方式停止和重启服务器不会导致任何数据丢失。

#### MySQL 客户端 (MySQL Client)

要访问你的 MySQL 数据库，你必须安装一个 Python 客户端，有时也称为驱动程序（driver）。有多种用于 Python 的 MySQL 驱动程序可供选择，所以与之前一样，如果你有自己偏好的驱动程序，请随意使用。

如果你需要推荐，我的首选驱动程序是 `pymysql`，你可以按如下方式将其安装到你的 Python 虚拟环境中：

```text
(venv) $ pip install pymysql cryptography
```

上面安装的 `cryptography` 包是 `pymysql` 的一个可选依赖项，需要用它来对 MySQL 数据库执行身份验证。

恭喜！你现在拥有了一个完整的环境，包括一个准备好被使用的空白 MySQL 数据库。如果你遵循了上述安装过程，你的数据库连接设置如下：

* **Hostname (主机名):** `localhost` (但在从 phpMyAdmin 容器连接时，请使用 `db` 作为主机名)
* **Port (端口):** `3306`
* **Database (数据库):** `retrofun`
* **Username (用户名):** `retrofun`
* **Password (密码):** 你为该用户选择的密码
* **Python driver (Python驱动):** `pymysql`

### PostgreSQL 数据库设置 (PostgreSQL Database Set Up)

PostgreSQL（通常简称为 Postgres）是另一种主流的开源关系型数据库系统，与 MySQL 类似，它也需要单独的服务器和客户端。

#### PostgreSQL 服务器 (PostgreSQL Server)

如果你可以访问现有的 PostgreSQL 服务器，那么你可以创建一个数据库和用户以供本书使用，然后跳到下一节来设置你的客户端。

本节提供在你的计算机上安装 PostgreSQL 以及 pgAdmin 管理应用程序的说明。这些说明基于 Docker 容器，并兼容三大主流操作系统。在你的计算机上安装 Docker 和 Docker Compose 的最简方法是通过 Docker Desktop。

将以下 Docker Compose 配置文件复制到项目目录中名为 `docker-compose.yml` 的文件中：

```yaml
version: '3'

services:
  db:
    image: postgres
    restart: always
    environment:
      POSTGRES_PASSWORD: changethis!
    ports:
      - "5432:5432"
    volumes:
      - db-data:/var/lib/postgresql/data
  admin:
    image: dpage/pgadmin4
    restart: always
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: changethis!
    ports:
      - 8080:80
    volumes:
      - admin-data:/var/lib/pgadmin
volumes:
  db-data:
  admin-data:
```

这份配置文件定义了一个名为 `db` 的服务，其 PostgreSQL 服务器运行在你计算机的 5432 端口上；以及第二个名为 `admin` 的服务，在 8080 端口上运行 pgAdmin。由于这两项服务都需要存储空间，因此也为它们创建了两个存储卷（volumes）。使用独立的存储卷来保存数据，可以确保即使容器被停止和重启，数据也能持久保留。

你需要检查并编辑上述配置中的三行内容：

* 将 `POSTGRES_PASSWORD` 更改为你喜欢的 PostgreSQL 管理员密码。
* 将 `PGADMIN_DEFAULT_EMAIL` 更改为你自己的电子邮件地址（仅用于登录）。
* 将 `PGADMIN_DEFAULT_PASSWORD` 更改为你喜欢的 pgAdmin 管理员密码。

准备好 `docker-compose.yml` 文件后，你可以使用以下命令启动服务：

```text
$ docker-compose up -d
```

第一次运行该命令时，Docker 必须下载 PostgreSQL 和 pgAdmin 的 Docker 镜像，因此可能需要一段时间。一旦这些镜像下载完毕，启动服务通常只需几秒钟。

在上述命令完成后，给你的计算机一到两分钟的时间来让一切完全启动，然后在 Web 浏览器的地址栏中输入 `http://localhost:8080` 以连接到 pgAdmin。

你可以使用在 `docker-compose.yml` 配置文件中为 `PGADMIN_DEFAULT_EMAIL` 和 `PGADMIN_DEFAULT_PASSWORD` 设置的邮箱与密码登录管理界面。

第一项任务是告诉 pgAdmin 关于 PostgreSQL 服务器的信息。点击 "Add New Server" (添加新服务器) 图标。在 "General" (常规) 标签页的 "Name" 字段中输入服务器名称，例如 `db`。

接着切换到 "Connection" (连接) 标签页，将 "Host name" (主机名) 设置为 `db`，这与 Docker Compose 配置中定义的 PostgreSQL 服务名称一致。将 "Port" (端口) 和 "Maintenance Database" (维护数据库) 设置保留默认值。将 "Username" (用户名) 更改为 `postgres`，并在 "Password" 字段中写入你在 `POSTGRES_PASSWORD` 设置中配置的密码。如果你不想以后再次输入密码，可以勾选 "Save password?" (保存密码？) 选项。

点击 "Save" (保存) 按钮后，pgAdmin 会将该服务器添加到左侧侧边栏，并开始向你显示关于其运行的实时统计信息。

下一步是创建一个全新的数据库，以便你可以用来运行本书中的示例。与 MySQL 一样，为每个数据库创建一个专用用户是一个良好的安全实践。要创建该用户，在侧边栏的 `db` 名称上右键点击，选择 "Create" -> "Login/Group Role..." (登录/组角色...)。

在 "General" 标签页中，为新用户输入一个名称，例如 `retrofun`。

切换到 "Definition" (定义) 标签页，并为该用户输入密码。然后切换到 "Privileges" (权限) 标签页。

该用户应开启 "Can login?" (可登录？) 和 "Inherit rights from the parent roles?" (从父角色继承权限？) 选项。为了提高安全性，最好禁用所有其他不必要的权限。

点击 "Save" 按钮以添加该用户。

然后再次在左侧的数据库上右键点击，选择 "Create" -> "Database..."。

为新数据库命名，也可以叫作 `retrofun`。将用户和数据库命名为同一名称是我觉得很方便的一种命名约定，因为每个用户将专门用于一个数据库。数据库的 "Owner" (所有者) 应该是 `postgres` 用户，即管理员。

点击 "Save" 来创建你的新数据库。

下一步是配置 `retrofun` 用户的权限，使其能够对新数据库拥有完全的访问权。在左侧侧边栏中，从 `db` 服务器开始展开树形视图，依次展开 "Databases" -> `retrofun` 数据库 -> "Schemas" -> 最后是 "public"。

在 `public` schema (模式) 上右键点击并选择 "Properties..."。然后选择 "Security" (安全) 标签页。

点击 "Privileges" (权限) 表格中的 "+" 添加新条目。在 "Grantee" (被授权人) 下选择 `retrofun` 用户。在 "Privileges" 列中勾选 "ALL" 选项，以赋予该用户对该 schema 的完全访问权限。

点击 "Save" 保存新的权限。

要停止 PostgreSQL 服务器，你可以从存放 `docker-compose.yml` 文件的目录中发出以下命令：

```text
$ docker-compose down
```

要再次启动服务器，像之前一样重复 "up" 命令：

```text
$ docker-compose up -d
```

由于数据存储在独立的卷中，你可以自由停止并重启服务器，且不会丢失任何数据。

#### PostgreSQL 客户端 (PostgreSQL Client)

最后一步是为 Python 安装一个 PostgreSQL 驱动程序。SQLAlchemy 支持一些 PostgreSQL 驱动，如果你有偏好，可以选择其中任何一个。

一个非常受欢迎且极其稳定的驱动程序是 `psycopg2`，你可以使用以下命令进行安装：

```text
(venv) $ pip install psycopg2-binary
```

稍后为了从 Python 连接到你的数据库，你需要知道连接详细信息。如果你遵循了上面的说明，那么这些信息是：

* **Hostname (主机名):** `localhost` (但在从 pgAdmin 容器连接时，请使用 `db` 作为主机名)
* **Port (端口):** `5432`
* **Database (数据库):** `retrofun`
* **Username (用户名):** `retrofun`
* **Password (密码):** 你为该用户选择的密码
* **Python driver (Python驱动):** `psycopg2`

### 数据库连接 URL (Database Connection URLs)

在使用 SQLAlchemy 时，要连接的数据库由具有以下结构的 URL 来表示：

```text
{dialect}{+driver}://{username}:{password}@{hostname}:{port}/{database}
```

MySQL 和 PostgreSQL 的 URL 分别使用 `mysql` 或 `postgresql` 作为方言 (dialect) 进行构建，再加上你数据库的具体连接详细信息。

以下示例假设用户密码是 `my-password`：

```python
# 使用 pymysql 的 MySQL
url = 'mysql+pymysql://retrofun:my-password@localhost:3306/retrofun'

# 使用 psycopg2 的 PostgreSQL
url = 'postgresql+psycopg2://retrofun:my-password@localhost:5432/retrofun'
```

SQLite 的数据库 URL 略有不同，因为这是一个进程内数据库，没有用户或服务器的概念。对于该数据库，方言名称是 `sqlite`，驱动程序可以省略。用户名、密码、主机名和端口也被省略，因为它们对于该数据库没有任何意义。最后，提供的是数据库文件的路径，而不是数据库名称。

以下示例展示了针对名为 `retrofun.sqlite` 的 SQLite 数据库的一些可能的数据库 URL：

```python
# 当前目录中的数据库文件
url = 'sqlite:///retrofun.sqlite'

# /home/miguel/retrofun 目录中的数据库文件
url = 'sqlite:////home/miguel/retrofun/retrofun.sqlite'

# C:\users\miguel\retrofun 目录中的数据库文件 (Microsoft Windows)
url = 'sqlite:///c:\\users\\miguel\\retrofun\\retrofun.sqlite'
```

如果你仔细观察这些 URL，你可能会认为 `sqlite:` 前缀之后的正斜杠（/）太多了，但实际上它们都是正确的。

第一个示例对数据库文件使用了相对位置（当前目录）。在这个 URL 中，前两个正斜杠是 `sqlite://` URL 前缀的一部分，第三个正斜杠是跟在用户名、密码、主机名和端口之后的那个；只是在这种情况下这四项为空，因此只需包含斜杠分隔符即可。

在第二个示例中，在方言和驱动程序之后有四个正斜杠。前三个正斜杠的作用与第一个示例中相同。第四个正斜杠标志着 SQLite 数据库文件绝对路径的开始，在此例中是 `/home/miguel/retrofun/retrofun.sqlite`。

第三个也是最后一个示例展示了在使用 Microsoft Windows 操作系统时如何提供绝对路径。紧跟在前三个正斜杠后面的是以磁盘驱动器开头并使用反斜杠作为路径组件分隔符的绝对路径。在 Python 字符串中，反斜杠字符需要通过输入第二个反斜杠来进行转义。

SQLite 数据库还提供了一个额外选项：内存数据库（in-memory database）。这对于临时数据库非常有用，比如在单元测试中使用的数据库。使用内存数据库时，所有数据都保存在进程的内存中，没有持久化。本书不会使用此选项，但了解它很有用。

```python
url = 'sqlite://'
```

在本书的所有示例中，数据库 URL 将会在外部进行配置，存放在名为 `DATABASE_URL` 的环境变量中。为了避免在每个 shell 会话中都要设置这个变量，请创建一个名为 `.env` 的文件（点后面跟着 env，通常称为 "dotenv" 文件），在文本编辑器中打开它，并像下面这样将你想使用的数据库 URL 写在里面：

```text
DATABASE_URL=sqlite:///retrofun.sqlite
```

上面的示例在当前目录下配置了一个名为 `retrofun.sqlite` 的 SQLite 数据库。

`python-dotenv` 包允许应用程序从 `.env` 文件中读取变量。通过 pip 安装它：

```text
(venv) $ pip install python-dotenv
```

在下方你可以看到一个如何在 Python 程序中读取 `DATABASE_URL` 变量的示例。将这段代码复制到项目目录下一个名为 `db.py` 的文件中，以便在你的计算机上尝试。

**代码清单 1 `db.py`：显示数据库 URL**

```python
import os
from dotenv import load_dotenv

load_dotenv()

print('Database URL:', os.environ['DATABASE_URL'])
```

运行这个示例，以确保你已正确配置了数据库 URL：

```text
(venv) $ python db.py
Database URL: sqlite:///retrofun.sqlite
```

---

# 数据库表 (Database Tables)



## SQLAlchemy Core 与 SQLAlchemy ORM

SQLAlchemy 库分为两个模块，称为 Core 和 ORM（对象关系映射的简称）。

Core 模块包含所有支持的数据库方言的数据库集成逻辑、用于描述数据库表的类集合，以及一个使用 Python 语言构造生成 SQL 语句的相当复杂的系统。

ORM 模块在 Python 应用程序和数据库之间引入了一个抽象层，允许许多数据库操作自动从对 Python 对象执行的操作中派生出来。

应用程序可以选择专门使用 SQLAlchemy Core，也可以结合使用 Core 和 ORM 中的元素。在本书中，你将学习使用一种组合的方法。

## 数据库引擎 (The Database Engine)

SQLAlchemy 使用“引擎”（engine）对象来管理与数据库的连接，这既适用于 Core 应用程序，也适用于 ORM 应用程序。`create_engine()` 函数在给定数据库 URL 的情况下构建引擎。下面你可以看到你在上一章中创建的 `db.py` 文件的更新版本，展示了如何从导入自 `.env` 文件的 `DATABASE_URL` 环境变量创建一个引擎对象：

**代码清单 2 `db.py`：创建一个 SQLAlchemy 引擎对象**

```python
import os
from dotenv import load_dotenv
from sqlalchemy import create_engine

load_dotenv()

engine = create_engine(os.environ['DATABASE_URL'])
```

可以向 `create_engine()` 函数传递额外的关键字参数来配置引擎。值得注意的选项包括：

* `echo=True`，让 SQLAlchemy 记录发送到数据库的每一条 SQL 语句。这在调试时是一个非常有用的选项。
* `pool_size=<N>`，为 SQLAlchemy 维护的连接池指定一个自定义大小（默认的连接池大小最多允许 5 个同时连接）。
* `max_overflow=<N>`，在激增的使用高峰期，可以在连接池大小之上创建的最大连接数（默认值为 10）。
* `future=True`，告诉 SQLAlchemy 1.4 使用较新的基于 2.0 的 API。

请查阅 `create_engine()` 的文档以查看所有可用选项的完整列表。

## 模型 (Models)

当使用 ORM 模块时，数据库表在应用程序中被定义为 Python 类。应用程序必须为所有这些类创建一个父类，在这个父类中可以配置所有表所共有的设置。这个父类被 SQLAlchemy 称为*声明性基类*（declarative base class），通常被命名为 `Model`，在某些情况下也命名为 `Base`。`Model` 类的子类集合代表了数据库的结构或模式（schema），通常被称为应用程序的“模型”（models）。

`Model` 类必须继承自 SQLAlchemy 的 `DeclarativeBase` 类。下面是更新后的 `db.py` 版本，它将 `Model` 定义为一个空类，没有任何自定义设置：

**代码清单 3 `db.py`：创建一个声明性基类**

```python
import os
from dotenv import load_dotenv
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase

class Model(DeclarativeBase):
    pass

load_dotenv()

engine = create_engine(os.environ['DATABASE_URL'])
```

为了帮助保持代码良好的组织结构，你在本书帮助下即将构建的应用程序的模型将被存储在它们自己的文件中，该文件将被称为 `models.py`。下一个代码示例展示了一个产品（products）数据库表模型的初步实现：

**代码清单 4 `models.py`：产品模型类**

```python
from sqlalchemy import String
from sqlalchemy.orm import Mapped, mapped_column
from db import Model

class Product(Model):
    __tablename__ = 'products'

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(64))
    manufacturer: Mapped[str] = mapped_column(String(64))
    year: Mapped[int]
    country: Mapped[str] = mapped_column(String(32))
    cpu: Mapped[str] = mapped_column(String(32))

    def __repr__(self):
        return f'Product({self.id}, "{self.name}")'
```

如果你曾经使用过较早版本的 SQLAlchemy，你可能会发现上述模型定义有很大的不同。在 2.0 版本中，SQLAlchemy 引入了与 Python 类型提示（type hints）的集成，这就是目前推荐的列定义语法较旧版本发生改变的原因。

如上所述，所有应用程序的模型类都必须继承自 `Model` 声明性基类，该基类从 `db.py` 导入。

`Model` 的子类使用类属性进行配置。`__tablename__` 属性定义了该类所代表的数据库表的名称。数据库表一个非常常见的命名约定是使用实体的小写复数形式，因此在这个例子中，该表被命名为 `products`。这与模型类名称的命名约定形成了对比，后者倾向于使用驼峰命名法的单数形式。

类中定义的其余属性代表了表中的列。`Mapped[t]` 类型声明用于定义每一列，其中 `t` 是分配给该列的 Python 类型，例如 `int`、`str` 或 `datetime`。对于像上面的 `year` 这样简单的列，这已经是所需的全部设置。如果需要为该列提供额外的选项，则将其赋值给一个提供这些选项的 `mapped_column()` 构造函数。

在上面定义的 `Product` 模型中，使用了一个选项来将 `id` 列标识为主键（primary key），这意味着该列中的值必须唯一标识表中存储的每个项目。在没有提供任何额外配置的情况下，SQLAlchemy 会默认将整型主键列配置为从 1 开始自动递增的数字。稍后你将学习定义主键的其他方法。

其余的列描述了产品拥有的属性。对于 `str` 类型的列，通过补充的 `String()` 选项添加了最大长度限制。并非所有的数据库都要求为字符串列指定长度，但最好始终包含一个长度以防万一。

该类中包含的 `__repr__()` 方法是一个特殊方法，它告诉 Python 应该如何打印该类的对象。添加此方法是可选的，但在调试或在 Python shell 中进行尝试时（在使用本书的过程中你经常会这样做），它作为一个辅助工具非常有用。

要创建模型类的实例，需要使用标准的类构造函数，将模型属性的值作为关键字参数传递进去。例如：

```python
c64 = Product(name='Commodore 64', manufacturer='Commodore')
```

上面的示例初始化了一个新的 `Product` 实例。SQLAlchemy 为所有模型类提供了一个默认的构造函数，该构造函数接受对其列的赋值操作。在这个特定的例子中，除了 `name` 和 `manufacturer` 之外，`c64` 的所有属性都将被设置为 `None`，因为在创建该对象时它们没有被赋予任何值。尽管这个对象是一个模型实例，但在此时，它只是一个普通的 Python 对象，并没有被存储或关联到任何数据库中。

**注意**

模型类的概念仅适用于使用 ORM 模块的应用程序。在使用 Core 模块时，是使用 `Table` 类的实例来表示数据库表的。

## 数据库元数据 (Database Metadata)

SQLAlchemy 将构成数据库的所有表定义维护在 `MetaData` 类的一个对象中。为了方便起见，它使用一个带有默认 `MetaData` 对象的 `metadata` 属性初始化了声明性基类。对于 `Model` 类，可以通过 `Model.metadata` 获取到这个元数据实例。当定义一个像 `Product` 这样的模型类时，SQLAlchemy 会在此属性中创建一个相应的表定义。

默认的 `MetaData` 配置有一个重要的限制，当项目达到一定的规模或复杂程度时，必然会引起问题。这与 `naming_convention` 选项有关，该选项告诉 SQLAlchemy 如何命名它在数据库上创建的索引和约束。你将在本章后面了解到这些是什么，但现在，你只需知道，就像表一样，索引和约束也需要有一个名称。

在 `MetaData` 对象中使用的默认命名约定为索引提供了一条命名规则，但没有为约束提供，因此 SQLAlchemy 在初始化所有约束时没有给出一个明确的名字，这导致它们拥有由数据库随意选择的任意名称。如果由于某种原因在之后的某个时刻需要修改或删除某个约束，这就成了问题，因为 SQLAlchemy 无法立刻知道如何通过名称定位到该约束。为了避免将来出现这种潜在的复杂情况，可以使用更完整的一套命名约定来初始化 `Model` 声明性基类，如下所示：

**代码清单 5 `db.py`：配置索引和约束的命名约定**

```python
import os
from dotenv import load_dotenv
from sqlalchemy import create_engine, MetaData
from sqlalchemy.orm import DeclarativeBase

class Model(DeclarativeBase):
    metadata = MetaData(naming_convention={
        "ix": "ix_%(column_0_label)s",
        "uq": "uq_%(table_name)s_%(column_0_name)s",
        "ck": "ck_%(table_name)s_%(constraint_name)s",
        "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
        "pk": "pk_%(table_name)s",
    })

load_dotenv()

engine = create_engine(os.environ['DATABASE_URL'])
```

`MetaData` 对象拥有一个具有重大意义的 `create_all()` 方法，因为它会创建与已定义的模型相关联的所有数据库表。以下是用法示例：

```python
Model.metadata.create_all(engine)
```

在这里，`create_all()` 方法会向由 `engine` 表示的数据库发出 SQL 语句，以创建所有模型引用的数据库表。顺着前面小节的代码示例来看，这个调用将会创建一个由 `Product` 模型定义的 `products` 表。

`create_all()` 的一个重要限制是它只会创建数据库中尚未存在的表，这意味着当模型类发生更改时，不能使用此方法将代码层的更改转移到相应的数据库表中。

可以用来修改现有表的一种变通方法是，在再次调用 `create_all()` 之前，先从数据库中删除旧的且过时的表版本。为了方便起见，`MetaData` 对象也有一个 `drop_all()` 方法，用于从数据库中移除所有表。下面的例子将所有表刷新到了它们最新的定义：

```python
Model.metadata.drop_all(engine)
Model.metadata.create_all(engine)
```

不幸的是，以这种方式更新数据库只适用于小型测试或原型开发阶段，因为 `drop_all()` 不仅会删除表，还会删除其中存储的所有数据。稍后你将学习如何通过迁移脚本使用 Alembic 以更有效的方式管理对数据库的更新。

**注意**

在使用 Core 模块时，应用程序必须手动创建数据库元数据对象。

## 会话 (Sessions)

在基于 ORM 的应用程序中，另一个重要的实体是*会话*（session）。会话对象维护了新增的、读取的、修改的和删除的模型实例的列表。

在会话中累积的更改会在会话被*刷新*（flushed）时，处于数据库事务的上下文中传递给数据库；这在大多数情况下是 SQLAlchemy 在需要时自动发出的操作。刷新操作会将更改写入数据库，但会保持数据库事务处于打开状态。

当会话被*提交*（committed）时，相应的数据库事务也会被提交，从而导致所有的更改被永久地写入到数据库中。

数据库事务是关系型数据库最重要的优势之一，旨在维护数据的完整性。作为事务一部分而被提交的更改是作为原子操作写入的，因此错误或意外中断永远不会导致写入了部分或不完整的数据。如果在会话处于活动状态时发生错误或失败，对会话执行的*回滚*（rollback）操作将回滚事务，并且撤销到该时刻为止在该会话中进行的所有更改。

下面的示例展示了如何将上一节中创建的 `c64` 对象添加到一个数据库会话中并进行提交：

```python
from sqlalchemy.orm import Session

with Session(engine) as session:
    try:
        session.add(c64)
        session.commit()
    except:
        session.rollback()
        raise
    print(c64)
```

管理数据库会话的最佳方式是将其作为上下文管理器（context manager）来创建。这确保了会话在最后会被妥善地关闭和处理。

会话是使用引擎对象初始化的。与引擎一样，`future=True` 选项可以在 SQLAlchemy 1.4 中使用，以配置会话使用 2.0 风格的 API。

会话对象被设计为累积更改，直到它们被提交或回滚。`add()` 方法用于向会话中插入一个新对象。`try/except` 块确保会话总是能被提交或回滚。如果在使用或提交会话期间发生错误，`except` 部分会执行回滚操作，以保证所有未能被提交的部分更改都会被丢弃。

正如前面提到的，SQLAlchemy 默认将整型主键列配置为自动递增的。当会话被刷新时（通常发生在 `commit()` 调用期间），数据库会将下一个可用的数字分配给新项的 `id` 属性，如果是添加的第一个条目，则分配 1。模型对象中任何未被设置的其他属性将在数据库中被记录为 NULL 值。

`try/except` 块之后的 print 语句旨在显示新分配的 `id` 值，正如在 `Product` 类的 `__repr__()` 方法中所实现的那样。

SQLAlchemy 提供了更简洁的处理会话的方法。一个常规的应用程序会有许多需要创建会话的地方，不得不在每一个地方传递引擎和其他选项可能会很不方便。`sessionmaker` 工厂函数提供了一种创建自定义 `Session` 类的方法，该类整合了所有的选项：

```python
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(engine)

with Session() as session:
    # ...
```

不得不将所有的数据库逻辑包装在 `try/except` 块中也会变得非常繁琐。在下一个例子中，由 `begin()` 方法启动的内部上下文管理器取代了异常处理：

```python
with Session() as session:
    with session.begin():
        session.add(c64)
    print(c64)
```

由 `session.begin()` 创建的上下文管理器在内部实现了 `try/except` 逻辑。它会在最后自动提交会话，如果有任何被抛出的异常，它会像之前一样回滚会话。在所有情况下，外部上下文管理器都会妥善地关闭会话。

鉴于应用程序需要能够轻松地访问会话对象，将基础的 `Session` 类也定义在 `db.py` 中是有意义的。这是该文件的完整版本，你将在本书的大部分内容中使用它：

**代码清单 6 `db.py`：创建一个会话类**

```python
import os
from dotenv import load_dotenv
from sqlalchemy import create_engine, MetaData
from sqlalchemy.orm import DeclarativeBase, sessionmaker

class Model(DeclarativeBase):
    metadata = MetaData(naming_convention={
        "ix": "ix_%(column_0_label)s",
        "uq": "uq_%(table_name)s_%(column_0_name)s",
        "ck": "ck_%(table_name)s_%(constraint_name)s",
        "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
        "pk": "pk_%(table_name)s",
    })

load_dotenv()

engine = create_engine(os.environ['DATABASE_URL'])
Session = sessionmaker(engine)
```

**注意**

会话对象仅适用于使用 ORM 模块的应用程序。当使用 Core 时，必须通过引擎连接发出相应的 SQL 语句来手动管理数据库事务。

## 第一个 SQLAlchemy 应用程序 (A First SQLALchemy Application)

本章前面的小节概述了 SQLAlchemy ORM 应用程序中最重要的组件，它们是：

* 引擎 (the engine)
* 模型 (the models)
* 数据库元数据 (the database metadata)
* 会话 (the session)

现在是时候看看这些组件如何在一个完整的应用程序中使用了。

正如在《前言》中所提到的，本书的所有示例都是围绕一家销售老式家用电脑的虚构公司 RetroFun 的需求而设计的。第一个完整的脚本将前面介绍的许多代码片段组合成一个应用程序，该程序从一个 CSV 文件中导入 RetroFun 提供销售的产品目录，并用它们填充一个 `products` 数据库表。

将下面的代码复制到与 `db.py` 和 `models.py` 位于同一目录下一个名为 `import_products.py` 的文件中。

**代码清单 7 `import_products.py`：从 CSV 文件导入产品**

```python
import csv
from db import Model, Session, engine
from models import Product

def main():
    Model.metadata.drop_all(engine)  # 警告：这将删除所有数据！
    Model.metadata.create_all(engine)

    with Session() as session:
        with session.begin():
            with open('products.csv') as f:
                reader = csv.DictReader(f)
                for row in reader:
                    row['year'] = int(row['year'])
                    product = Product(**row)
                    session.add(product)

if __name__ == '__main__':
    main()
```

该应用程序从 `db.py` 中导入了 `Model` 和 `Session` 类以及 `engine` 实例。它还从 `models.py` 中导入了 `Product` 模型类。

`main()` 函数是发出所有数据库操作的地方。首先调用元数据对象的 `drop_all()` 和 `create_all()` 方法。这些操作确保了 `products` 表被从头开始重新创建，以匹配 `Product` 模型的定义。

接下来，使用双重上下文管理器的方法启动一个数据库会话，从而使会话中进行的所有更改在结束时能够自动地、原子地被提交。

剩下的就是导入逻辑，从第三个专门用于打开包含待导入数据的 CSV 文件的上下文管理器开始。在打开文件时使用上下文管理器非常方便，因为这可以确保文件在最后会自动被关闭。

Python 在其标准库中包含了一个 `csv` 模块。该模块中的 `DictReader` 类被用来在 for 循环中一次读取 CSV 文件的一行。每一行作为一个字典返回，字典的键是列名（列名由 CSV 文件的第一行给出）。所有列的值均作为字符串返回。我们精心挑选了 CSV 的列名，使其与 `Product` 模型属性的名称相匹配，但是 `year` 字段必须手动转换为整数才能符合 `Product` 模型的定义。

通过将每一行字典的内容作为关键字参数直接传入，从而创建了 `Product` 模型的实例。然后将每个产品模型实例都添加到数据库会话中。

当遍历 CSV 文件行数据的 for 循环退出时，`session.begin()` 上下文管理器将刷新并提交会话，然后外部的上下文管理器将关闭会话。刷新操作将把从 CSV 文件导入的所有产品写入到一个数据库事务中，随后的提交操作将使这些更改永久生效。如果在这个过程中发生错误，会话将被回滚，任何内容都不会被写入数据库。

准备好试试这个应用程序了吗？确保你的项目目录中有 `import_products.py`、`db.py` 和 `models.py`。该目录中还应该有一个 `.env` 文件，其中按照第 1 章中的说明通过 `DATABASE_URL` 变量配置了一个活动的数据库。

你还需要在项目目录下有一份名为 `products.csv` 文件的副本，其中包含了所有的产品数据。你可以从本书的 GitHub 仓库下载该文件。

确保你的 Python 虚拟环境已经激活，然后按如下方式运行脚本：

```text
(venv) $ python import_products.py
```

不应该有任何输出，但当脚本结束时，你的数据库中应该有一个被填充好数据的 `products` 表。如果你有数据库管理工具来检查你的数据库，你可以随意用它来审查这张新表。

## 查询 (Queries)

有了数据库中已填充数据的表，现在正是开始学习如何发出查询的完美时机。如果你过去曾经使用过 SQLAlchemy，请注意，从 1.4 版本开始，SQLAlchemy 在构造 ORM 查询的方式上引入了重大的改变。你可能熟悉的传统查询实现方式仍然可用，但在本书中仅使用新的查询风格。SQLAlchemy 文档将新的查询风格称为“2.0 查询风格”（2.0 query style），但当通过 `future=True` 选项创建引擎和会话对象时，这种风格的查询同样可以在 1.4 版本中使用。

与新数据库进行交互最简单的方法就是打开一个 Python shell，从中你可以交互式地发出查询。你可以按如下方式导入引擎对象以及模型和会话类：

```python
>>> from db import Session
>>> from models import Product
```

然后你可以创建一个会话：

```python
>>> session = Session()
```

这是不同于使用上下文管理器的另一种创建会话的方法。使用上下文管理器处理会话在应用程序中是非常方便的，但当在 Python 提示符下进行交互式操作时，它会造成一定的阻碍，因此在这种上下文中直接创建更胜一筹。

### 查询定义 (Query Definition)

关系型数据库使用 `SELECT` 关键字来实现查询。SQLAlchemy 提供了具有类似功能的 `select()` 函数。最简单的查询是返回一个表中的所有元素。以下是如何定义一个检索数据库中存储的所有产品的查询：

```python
>>> from sqlalchemy import select
>>> q = select(Product)
```

`select()` 函数接收需要检索的项目作为参数。当把一个模型类作为参数传入时，SQLAlchemy ORM 会检索该模型的所有属性，并透明地返回 Python 对象。

有时，查看执行该查询时将要发送到数据库的实际 SQL 代码是很有帮助的。当打印一个查询时，可以看到与 SQLAlchemy 查询对象相关联的 SQL 代码：

```python
>>> print(q)
SELECT products.id, products.name, products.manufacturer, products.year,
products.country, products.cpu
FROM products
```

在这里你可以看到在 `select()` 函数中传入的 `Product` 类是如何被转换为一个检索表的所有属性的 `SELECT` 语句的。

### 查询执行 (Query Execution)

查询对象被创建之后，必须将其交给会话，会话会通过由引擎维护的连接，将查询发送到数据库驱动程序去执行。执行此操作最通用的方法是使用会话的 `execute()` 方法：

```python
>>> r = session.execute(q)
>>> list(r)[(Product(1, "Acorn Atom"),), (Product(2, "BBC Micro"),), ..., (Product(149, "GEM 1000"),)]
```

`execute()` 方法返回一个结果对象。这是一个可以获取到查询结果的可迭代（iterable）对象。在上面的练习中，为了强制获取并显示所有的结果，将该可迭代对象转换成了列表。你的终端将会显示一长串产品列表。

`execute()` 返回的结果对象上的 `all()` 方法达到了与使用 `list()` 进行转换相同的效果：

```python
>>> session.execute(q).all()[(Product(1, "Acorn Atom"),), (Product(2, "BBC Micro"),), ..., (Product(149, "GEM 1000"),)]
```

除了 `all()` 之外，结果对象还有其他方法用来获取查询的第一个结果，这是一个非常普遍的需求：

* `first()` 返回第一条结果行，如果没有结果则返回 `None`。如果结果集中还有更多行，它们会被丢弃。
* `one()` 返回第一条也是唯一的一条结果。如果有零行或多于一行的结果，将引发异常。
* `one_or_none()` 返回第一条也是唯一的一条结果，如果没有结果则返回 `None`。如果有两行或多行结果，将引发异常。

将结果作为可迭代对象是非常高效的，因为 SQLAlchemy 仅在需要时才去检索相应的行。这意味着对于返回海量结果的查询，你不必将所有的结果全部拉取到一个列表中，而是可以随着它们的加载来处理结果。在应用程序中，你通常会在 for 循环中遍历结果：

```python
>>> r = session.execute(q)
>>> for row in r:
...     print(row)
...
(Product(1, "Acorn Atom"),)
(Product(2, "BBC Micro"),)
...
(Product(149, "GEM 1000"),)
```

请注意每条结果的结构。这里是与其余结果隔离开来的第一条结果：

```python
(Product(1, "Acorn Atom"),)
```

这不是一个简单的 `Product` 实例。SQLAlchemy 将每个结果作为一个元组（tuple）返回，因为查询有时在每行中会返回多个值（稍后你将看到相关的例子）。由于 SQLAlchemy 并不知道预期每行会有多少个结果，因此它总是将每一行作为一个元组返回。这个查询每行仅返回单个值，所以每个元组里面都只有一个元素。

如果你知道你期望每行只接收一个单一的值，那么你可以使用 `scalars()` 便捷方法来执行该查询：

```python
>>> session.scalars(q).all()[Product(1, "Acorn Atom"), Product(2, "BBC Micro"), ..., Product(149, "GEM 1000")]
```

使用 `scalars()` 时，SQLAlchemy 会返回一个不同的“结果”对象，该对象只会在每个结果行的第一个值上进行迭代。如果查询每行返回多个值，那么每行中的其他附加值都会被丢弃。`all()`、`first()`、`one()` 和 `one_or_none()` 方法同样可以在 `scalars()` 返回的结果对象上使用。

同样为了方便起见，还存在一些额外的查询执行方法，将 `scalars()` 结合 `first()`、`one()` 和 `one_or_none()` 操作在一起。给定一个查询 `q`，这些附加方法分别是：

* `scalar(q)` 等同于 `scalars(q).first()`，它返回第一条结果行的第一个值，如果查询没有结果则返回 `None`。
* `scalar_one(q)` 等同于 `scalars(q).one()`，它返回唯一的一条结果行的第一个值，如果有零行或多于一行的结果，则引发异常。
* `scalar_one_or_none(q)` 等同于 `scalars(q).one_or_none()`，它返回唯一一条结果行的第一个值，如果没有结果则返回 `None`。如果有两行或多行结果，它会引发异常。

下一个例子展示了获取第一条结果行第一个值的一种紧凑方法：

```python
>>> r = session.scalar(q)
>>> r
Product(1, "Acorn Atom")
```

### 过滤器 (Filters)

一个仅包含 `select()` 语句的查询会返回所有可用的项目，这有时很有用，但并不常见。在很多情况下，应用程序可能只想检索全部项目的其中一个子集，也即可能是满足某些条件的项目。

应用程序可以像上面所示的那样检索全部结果，然后再丢弃那些不感兴趣的结果，但这种方式效率可能非常低，尤其是对于非常大的表而言。数据库天生就是为了执行过滤以及只返回期望的结果而设计的，其方式要比应用程序自己做的事情高效得多。

在 SQLAlchemy 中，可以使用 `where()` 子句向查询对象添加过滤器。下面的示例展示了如何仅检索由 Commodore 制造的产品。欢迎在你的 Python 会话中自由地尝试一下这个查询。

```python
>>> q = select(Product).where(Product.manufacturer == 'Commodore')
>>> session.scalars(q).all()[Product(39, "PET"), Product(40, "VIC-20"), ..., Product(48, "Amiga")]
```

SQLAlchemy 实现了一个高度复杂的解决方案来定义过滤器，它将模型类的类属性与标准 Python 运算符（例如 `==`）结合在一起。接下来的示例在查询中使用了 `>=` 运算符，该查询检索了 1990 年之后制造的所有产品：

```python
>>> q = select(Product).where(Product.year >= 1990)
```

尝试使用 `session.scalars()` 执行此查询，看看返回了哪些产品。

可以多次给出 `where()` 语句以指定多个条件。下一个例子仅检索了 Commodore 公司在 1980 年制造的产品：

```python
>>> q = (select(Product)
         .where(Product.manufacturer == 'Commodore')
         .where(Product.year == 1980))
```

也可以在单个 `where()` 中将两个或更多的过滤器作为多个参数给出，以获得相同的结果：

```python
>>> q = select(Product).where(Product.manufacturer == 'Commodore', Product.year == 1980)
```

如上所示组合多个过滤器可以有效地对它们应用 AND 逻辑运算符。有时，查询可能需要通过 OR 运算符来组合过滤器，SQLAlchemy 通过 `or_()` 函数提供了这一功能。下面的示例返回了在 1970 年之前或在 1990 年之后制造的产品：

```python
>>> from sqlalchemy import or_
>>> q = select(Product).where(or_(Product.year < 1970, Product.year > 1990))
```

尽管将多个参数传递给 `where()` 子句时就隐含了 AND 逻辑运算符，但也可以使用 `and_()` 函数明确地给出它。NOT 一元运算符同样可以以 `not_()` 函数的形式使用。

另一个非常有用的过滤器是 LIKE 运算符，它可以用来实现简单的搜索功能。以下示例检索名称中包含单词 Sinclair 的所有产品：

```python
>>> q = select(Product).where(Product.name.like('%Sinclair%'))
```

在模型的列属性上可用的 `like()` 方法接受一个搜索模式字符串，并返回所有匹配此模式的结果。该模式定义了要搜索的文本，通过充当通配符的 `%` 字符（可以匹配零个、一个或多个字符）和 `_` 字符（仅匹配一个字符）进行了扩展。以下是 `like()` 过滤器的一些其他示例模式：

* `Sinclair%` (以 `Sinclair` 开头的项目)
* `%Sinclair` (以 `Sinclair` 结尾的项目)
* `% Sinclair` (以空格和紧随其后的 `Sinclair` 结尾的项目)
* `R__%` (以字母 `R` 开头，其后至少还有两个字符的项目)
* `_` (长度仅为一个字符的项目)

`like()` 函数是区分大小写的。对于不区分大小写的搜索，可以改用 `ilike()` 函数。

可以使用定义了下限和上限这两个条件的 `where()` 子句来请求一定范围内的项目，但是使用模型类的列属性暴露的 `between()` 方法会更加清晰。下面的例子返回的是 20 世纪 70 年代制造的产品：

```python
>>> q = select(Product).where(Product.year.between(1970, 1979))
```

你试过查看这些查询生成的 SQL 代码了吗？最后那个查询看起来是这样的：

```python
>>> print(q)
SELECT products.id, products.name, products.manufacturer, products.year,
products.country, products.cpu
FROM products
WHERE products.year BETWEEN :year_1 AND :year_2
```

在这里你可以看到，在查询过滤器中定义的字面值并没有被插入到最终渲染的 SQL 中。相反，它们被替换成了占位符参数，比如上面的 `:year_1` 和 `:year_2`。这是一种既定的防止 SQL 注入攻击的安全实践，SQLAlchemy 会自动实现这一点。

出于调试的目的，你可能想看到包含实际字面值的 SQL 查询。虽然这样做可能不安全且不应被用于生成意图执行的 SQL 语句，但下面的例子展示了如何告诉 SQLAlchemy 把字面值参数一并渲染到查询中去：

```python
>>> print(q.compile(compile_kwargs={'literal_binds': True}))
SELECT products.id, products.name, products.manufacturer, products.year,
products.country, products.cpu
FROM products
WHERE products.year BETWEEN 1970 AND 1979
```

### 结果的排序 (Order of Results)

上述查询按照数据库服务器选择的顺序返回被请求的数据，但关系型数据库能够极其高效地对结果进行排序，从而以应用程序觉得最方便的顺序提供数据。你可以向查询中添加 `order_by()` 方法以指定所需的顺序。

下面的例子检索按照它们的名字以字母顺序排序的产品：

```python
>>> q = select(Product).order_by(Product.name)
>>> session.scalars(q).all()[Product(10, "464 Plus"), Product(11, "6128 Plus"), ..., Product(127, "ZX Spectrum")]
```

也可以通过对传递在 `order_by()` 子句中的列属性调用 `desc()` 方法来进行逆序排序。下面的例子根据产品的制造年份返回产品，最新的产品排在最前面：

```python
>>> q = select(Product).order_by(Product.year.desc())
>>> session.scalars(q).all()[Product(6, "A7000"), Product(33, "Falcon"), ..., Product(74, "Honeywell 316")]
```

有很多情况仅仅一个排序条件是不够的。比如在最后一个例子中，所有在同一年制造的电脑都是以任意顺序返回的。`order_by()` 方法接受多个参数，每个参数都会增加一层新的排序级别。通过按产品名称进行二次排序，可以对前面的示例进行改进：

```python
>>> q = select(Product).order_by(Product.year.desc(), Product.name.asc())
```

请注意 `asc()` 方法，它用于指定产品名称按升序排序。默认情况下就是升序的，所以实际上不需要显式地包含此方法，但是有时候，明确说明排序方式可以使查询变得更加清晰。

### 访问单列数据 (Access to Individual Columns)

在到目前为止的所有示例查询中，请求的数据都是 `products` 表中的整行数据，SQLAlchemy ORM 会将它们映射为 `Product` 模型类的实例。虽然以这种方式查询 ORM 实体非常普遍，但 `select()` 函数非常灵活，还可以用来处理更加细粒度的数据。

举个例子，一个应用程序可能只需要检索单个列的数据。在下一个查询中，只检索了产品的名称：

```python
>>> q = select(Product.name)
>>> session.scalars(q).all()
['Acorn Atom', 'BBC Micro', ..., 'GEM 1000']
```

如前所述，`select()` 函数并不局限于每个结果行仅检索一个单值，实际上，在同一个查询中它可以请求好几个值。以下查询获取了每个产品的名称和制造商：

```python
>>> q = select(Product.name, Product.manufacturer)
>>> session.execute(q).all()[('Acorn Atom', 'Acorn Computers Ltd'), ('BBC Micro', 'Acorn Computers Ltd'), ...]
```

请注意本例必须使用 `session.execute()` 来执行，这样在每行结果中的这对值就会作为元组被返回。

### 聚合函数 (Aggregation Functions)

`select()` 函数也可以与 SQL 函数一起使用，在检索数据时即时对其进行评估计算并转换数据。一个非常有用的函数是 `count()`，它用一个统计计数来取代所有的结果行，从而得出有多少行的结果。下一个例子找出了数据库中存储了多少种产品：

```python
>>> from sqlalchemy import func
>>> q = select(func.count(Product.id))
>>> r = session.scalar(q)
>>> r
149
```

上述使用的 `count()` 函数将结果列表缩减为一个单一的值，由于这个原因，需要使用 `scalar()` 方法来检索它。在本例中，使用 `Product.id` 作为计算结果的参数是随意的，你可以给定 `Product` 类的任何列属性，结果都会是一样的，因为其所包含的数据本身并不重要。上述查询还有一种不要求随机挑选某列即可得出结果总数的替代形式：

```python
>>> q = select(func.count()).select_from(Product)
>>> r = session.scalar(q)
>>> r
149
```

在这种第二种形式中，`count()` 函数在未指定要计算何种数据的情况下，不接受任何参数来表明你希望计算结果的数量。使用这种格式时，必须添加 `select_from()` 方法来配置要在查询中使用的表，因为此时 SQLAlchemy 无法从提供给 `select()` 函数的参数中自动推断出该表。

另一对有用的 SQL 函数是 `min()` 和 `max()`。接下来的例子返回了数据库中产品的最早和最晚的制造年份：

```python
>>> q = select(func.min(Product.year), func.max(Product.year))
>>> r = session.execute(q)
>>> r.first()
(1969, 1995)
```

这个查询必须使用 `execute()`，因为每行它都会取回两个值。`min()` 和 `max()` 函数将结果列表缩减为单行，因此没有理由像在前面示例中那样使用 `all()` 来取回结果。当提前知道将会只有一条结果行时，`first()` 或 `one()` 方法会更加方便，对于不返回单个结果行的查询，后者会抛出异常。

### 结果分组 (Result Grouping)

在当前状态下，数据库中只拥有产品这一作为一等实体（first-class entity）的表，但有时应用程序可能有兴趣去检索一些相关的数据属性，比如制造商。以下是试图从这张表中获取计算机制造商列表的一次尝试：

```python
>>> q = select(Product.manufacturer).order_by(Product.manufacturer)
>>> session.scalars(q).all()['Acorn Computers Ltd', 'Acorn Computers Ltd', ..., 'West Computer AS']
```

但是当然，这存在一个问题。尽管该查询仅检索了制造商，但被查询的表里面包含的是产品，因此每个结果行实际上对应的是一个产品，如果在数据库中有多个产品属于同一个制造商，那么该制造商就会出现多次。“Acorn Computers Ltd” 作为按字母顺序排序时的第一个制造商，以头六个结果的形式出现在了这里，因为它旗下有六种不同的计算机型号。

每当一个数据库查询可能返回重复结果时，添加到其中的 `distinct()` 子句会告诉数据库将相同的结果合并起来：

```python
>>> q = select(Product.manufacturer).order_by(Product.manufacturer).distinct()
>>> session.scalars(q).all()['Acorn Computers Ltd', 'AGAT', ..., 'West Computer AS']
```

你可能会被诱导将 `distinct()` 子句与 `count()` 聚合函数结合使用，以查明数据库中存在多少个制造商。不幸的是，在使用 `count()` 聚合函数时，`distinct()` 子句是不起作用的，因为数据库在遇到 `distinct()` 之前就先评估了该函数。当你需要统计去重结果的数量时，可以在被统计的项目上，也就是在 `count()` 函数内部，去调用一个 `distinct()` 方法：

```python
>>> q = select(func.count(Product.manufacturer.distinct()))
>>> session.scalar(q)
76
```

使用 `distinct()` 来合并结果的做法是有局限性的，因为两个结果行必须完全相同，数据库才能把它们合并成一行。例如，这种解决方案无法生成一个包含每个制造商列表以及它们首年和末年活跃时间的报告，因为把 `Product.year` 作为第二个值添加进去，就会改变 `distinct()` 合并在一起的结果依据。

`group_by()` 子句提供了一种更具灵活性的结果分组解决方案。上面那个返回制造商列表的查询也可以使用 `group_by()` 来创建，如下所示：

```python
>>> q = (select(Product.manufacturer)
         .group_by(Product.manufacturer)
         .order_by(Product.manufacturer))
```

结果是相同的，但在使用 `group_by()` 时，可以在查询中添加额外的列，前提是使用了一个函数将每一组聚合为单个值。下一个例子获取了制造商的列表、它们开始及结束运营的年份，以及它们生产了多少种型号：

```python
>>> q = (select(
             Product.manufacturer,
             func.min(Product.year),
             func.max(Product.year),
             func.count()
         )
         .group_by(Product.manufacturer)
         .order_by(Product.manufacturer))
>>> session.execute(q).all()[('Acorn Computers Ltd', 1980, 1995, 6), ..., ('West Computer AS', 1984, 1984, 1)]
```

当以这种方式进行分组时，数据库会使用诸如 `min()`、`max()` 和 `count()` 的函数，将在正在被合并的实体组中的不同值缩减掉。使用 `group_by()` 的查询允许其结果值要么是在 `group_by()` 调用中被显式引用的，要么是已被某个函数聚合的。包含任何其他的结果值都会产生错误，因为在经过分组后的单行结果中不可能容纳下多行值。

之前你已经看到了，`where()` 方法可被用于对查询返回的结果集进行过滤。`where()` 中的给定条件在对结果进行分组之前进行评估运算，因此这个子句不能用来过滤已分组的结果。类似于 `where()`，`having()` 子句被用来过滤已分组且聚合后的结果。下面是一个查询，用于获取拥有五个或更多型号产品的制造商列表，以及实际的数量：

```python
>>> q = (select(
             Product.manufacturer,
             func.count()
         )
         .group_by(Product.manufacturer)
         .having(func.count() >= 5)
         .order_by(Product.manufacturer))
>>> session.execute(q).all()[('Acorn Computers Ltd', 6), ('Amstrad', 7), ..., ('Timex Sinclair', 6)]
```

你可能会注意到，在这个示例中，`count()` 函数出现了两次。首先是在 `select()` 部分使用，以便将其包含在结果中，然后是在 `having()` 方法中第二次使用，这样就可以根据这个值来对条目进行过滤。

为了确保每个制造商的产品数量计数只被写出一次，可以使用 `label()` 方法来将一个标签关联到计算结果上，然后便可以在两个需要该计数的地方使用这个标签：

```python
>>> num_products = func.count().label(None)
>>> q = (select(
             Product.manufacturer,
             num_products
         )
         .group_by(Product.manufacturer)
         .having(num_products >= 5)
         .order_by(Product.manufacturer))
```

`label()` 方法的参数就是给这个标签起的名字。当该参数为 `None` 时，SQLAlchemy 会自动生成该名称，以确保所选取的是一个唯一的名称。让 SQLAlchemy 自己去选取名称是没问题的，因为真正重要的是该标签实例已被分配到了 `num_products` 变量上。但不管怎么说，如果你还是希望为其提供一个自定义的名称，这也是被允许的：

```python
>>> num_products = func.count().label('num_products')
```

### 分页 (Pagination)

对于返回庞大结果列表的查询，一种常见的做法是将返回的结果数量限制在某个最大值内。添加到查询中的 `limit()` 方法可以设定结果的最大数量。在下一个查询中，返回了最多三个按字母顺序排序的产品：

```python
>>> q = select(Product).order_by(Product.name).limit(3)
>>> session.scalars(q).all()[Product(10, "464 Plus"), Product(11, "6128 Plus"), Product(6, "A7000")]
```

给结果数量设置一个限制是防止查询获取了过多难以处理的数据的一种良好实践。当发出可能会得到漫长返回结果的查询时，一种常见的设计模式是提供*分页*（pagination）选项，从而使结果可以被分块地获取。在交互式或网络应用程序中，经常会向用户提供根据给定页面大小向前及向后翻阅结果的选项功能。

实施查询结果的分页功能涉及到了两个方面：使用 `limit()` 方法设置一个页面大小，以及指示应该从什么位置开始获取结果。

选择起始位置最简单的方法就是向查询中添加 `offset()` 方法。该方法为待检索的结果设置一个起始索引。上面的示例查询可以通过为其添加一个 `offset(0)` 来将其一般化。例如检索由三个结果组成的一页当中的第二页，查询可以这样完成：

```python
>>> q = select(Product).order_by(Product.name).limit(3).offset(3)
>>> session.scalars(q).all()[Product(131, "Aamber Pegasus"), Product(84, "ABC 80"), Product(5, "Acorn Archimedes")]
```

通常认为使用 `offset()` 进行分页存在问题，首先是因为在多数数据库当中这个操作并没有一个能高效实现的机制，不过更重要的是，如果面对那些经常更新的数据集，它有可能会提供令人困惑的结果。继续参考前文的示例，假设在用户浏览完第二页的结果之后，向 `products` 表中添加了一个名为“AAA”的新产品，那么当用户进而请求浏览第三页的内容时，所有的排序位置都会被往下顺移一位，而在此时请求 `offset(6)` 就会发现，排在第一位的项又变回了“Acorn Archimedes”。同理可知，要是删除了一个产品，排在该被删项目后面所有项的位置都会被往上顺移一位，而这可能导致当向下一页翻阅查询结果的时候，原本该在此处显示的产品被直接跳过去了。

一种更稳健的用于指定从何处开始返回结果的方法是使用最后返回的项作为参考引用。要想通过这种方法查得第二页的结果，其查询的形式应该会是：

```python
>>> q = select(Product).order_by(Product.name).where(Product.name > 'A7000').limit(3)
```

上面的这行查询返回的结果和之前的一样，只不过这么写带来的好处是以后再插入或者删除掉某些项的话，它就不会引起任何结果会被重复显示又或者是被略过去了的情形。然而这么干还是有个缺点的，那就是在向前浏览数据的时候事情就会稍微变得有一点点复杂起来了。譬如在看了看第二页的结果之后，若是再发起一次打算返回第一页去的查询，其长相应该会是：

```python
>>> q = (select(Product)
         .order_by(Product.name.desc())
         .where(Product.name < 'Aamber Pegasus')
         .limit(3))
>>> session.scalars(q).all()[Product(6, "A7000"), Product(11, "6128 Plus"), Product(10, "464 Plus")]
```

但这看起来已不再是第一页了。本来在那里的 `order_by()` 子句不得不加上 `desc()` 以把它给反转过来，唯有这样这条查询才能引用到那些排在触发了第二页分页开始的产品“Aamber Pegasus”紧跟其前的三项，而正是这操作导致了得出来的结果呈现倒序排列。在正式展示给用户之前，得需要在应用程序当中先把这些返回的结果给反序倒腾一遍。

到底该在开发中采用哪一种作为你的分页功能方案，则需要根据每一项的具体案例作相应的定夺。`offset()` 方法在实施落地上更简单一些，也能够随随便便地就允许用户在任意页面之中切换请求的数据结果，这仅仅只需要动用简单的乘法去运算出那一处偏移的数值而已。所以当如果整个数据集的变动并不那么常见的情形之下，这大概会是最为适合的一种可选择项了。

相对应的另外一种用上 `where()` 的解决法子就非常的扎实且牢靠了，不管其数据集里的资料发生了怎样的一些变更情况也好，它都决不会对呈现的项目生出半分的重复或跳漏发生，然而得到这个优势需要牺牲换来的则是在它开发上的愈发繁杂性。并且另外还有一点，`where()` 的应对方法并不可提供那些个随心所欲的跳跃查找行为，其只会单单地让用户局限于一页接着一页这般每次只能按序朝前亦或是朝后去顺着翻看。

### 根据主键获取元素 (Obtain an Element by its Primary Key)

一种非常实用的查询类型是检索数据库表中与给定的主键值相匹配的元素。当找到了相关项目时，该查询会返回一个结果，而如果给定的键值不存在，则什么也不会返回。由于主键从定义上就具有唯一性，所以此类查询绝对不会返回多于一个的结果。借着你上方学到的知识，现在的你早已经有那个能力去构建一条满足此目的的查询了。这里有一个示例查询，它所干的事情就是把其内部的 `id` 设为 23 的那个商品给拉取出来：

```python
>>> q = select(Product).where(Product.id == 23)
>>> session.scalar(q)
Product(23, "CT-80")
```

由于这个查询实在是再普遍不过了，为此 SQLAlchemy 甚至特别提供了一个能够直达目标的快捷方式。接下来的例子就会为你作一番示范，该如何利用会话对象的那个 `get()` 方法发出一条与上方完全别无二致的查询来：

```python
>>> session.get(Product, 23)
Product(23, "CT-80")
```

正如同上方的那个较长的写法那般，万一它所给到的主键数值在此张数据表中完全就是查无此物的话，那么此时这查询它的返回值自然就会是个 `None`。

## 索引 (Indexes)

你可能想知道数据库是如何搜索信息，并且高效地做到这一点的。数据库实现了各种算法来浏览数据，在被要求执行特定查询时，数据库会决定在这些算法中哪些是适用的，以及哪些用起来最高效。

有一种总是可用的搜索算法：*全表扫描*（table scan）。全表扫描操作的内容是：在读取条目时，依次对表中的所有行逐个评估验证查询的过滤器条件。这听起来似乎效率并不高，对吧？

全表扫描是最后的手段，数据库只有在没有其他选项可用时，或者在要搜索的数据少到使用更复杂的搜索算法已没有任何优势时，才会使用该操作。

作为一名数据库设计人员，你的工作就是研究应用程序发出的查询，并确保数据得到了正确的*索引化*（indexed），以便在处理这些查询时能提供更高级的搜索选项来提供支持。

当一列被标记为已索引时，数据库将为该列中的数据维护一个二叉树结构，从而允许非常高效的搜索和排序。浏览本章中展示的示例查询，可以发现所有的搜索操作都是在 `products` 表的以下列中完成的：

* `id`
* `name`
* `manufacturer`
* `year`

`id` 列是表的主键，数据库会自动对其进行索引，因此对该列的搜索已经被优化了。然而，`name`、`manufacturer` 和 `year` 列在 `where()`、`group_by()` 和 `order_by()` 子句中被使用过，并且目前尚未被索引，这意味着当查询中包含这些列时，数据库就必须对表进行扫描。

那么剩下的两列 `country` 和 `cpu` 呢？在前面的任何示例查询中都没有引用这两列，因此就这些查询而言，为它们建立索引没有任何好处。事实上，由于维护索引会在性能和磁盘空间方面带来双重开销，因此对于这两列，最好不要为它们建立索引。如果后续实现涉及了这两列的其他查询，到那时就需要重新评估这一决定了。

在使用 SQLAlchemy 时，可以在模型定义阶段，通过为列添加 `index=True` 选项来将该列标记为已索引。以下是利用索引进行了扩展后的 `Product` 模型类：

**代码清单 8 `models.py`：向模型添加索引**

```python
class Product(Model):
    __tablename__ = 'products'

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(64), index=True)
    manufacturer: Mapped[str] = mapped_column(String(64), index=True)
    year: Mapped[int] = mapped_column(index=True)
    country: Mapped[str] = mapped_column(String(32))
    cpu: Mapped[str] = mapped_column(String(32))

    def __repr__(self):
        return f'Product({self.id}, "{self.name}")'
```

## 约束 (Constraints)

另一个良好的数据库设计实践是为列分配适当的*约束*（constraints）。`Product` 模型已经具有一个名为 `PRIMARY KEY`（主键）的约束，它是通过 `primary_key=True` 选项在 `id` 列上启用的。这就将 `id` 列指定为了 `products` 表的主键。

除了 `PRIMARY KEY` 之外，另外两个常用的约束是 `UNIQUE`（唯一）和 `NOT NULL`（非空）。

拥有 `UNIQUE` 约束的列不允许出现重复值。在 `Product` 模型中，对于 `name` 列来说这将是个不错的选择，以确保不存在两个同名的产品。要想向列中添加此约束，要在 SQLAlchemy 中使用 `unique=True` 选项。

`NOT NULL` 约束可防止一列出现空值或未定义的值。这个约束也可以反过来理解，即没有 `NOT NULL` 约束的列被认为是可选的（optional）。使用 `Mapped[t]` 类型语法定义的列默认会获得 `NOT NULL` 约束，如果要创建一个允许具有 `NULL` 值的列，必须将类型提示更改为 `Mapped[Optional[t]]`。目前可以将 `country` 和 `cpu` 视为可选的，但是一如既往，随着这些列的作用变得更加明确，这一设定可能需要随之更改。

**注意**

在 SQLAlchemy 1.x 版本中，当使用基于 `Column()` 构造函数的传统列定义语法时，`nullable=True` 选项是默认值并用于表示一个可选列，而对于必需提供值的列，必须添加 `nullable=False`。

下面你可以看到一个更新后的 `Product` 模型类，其中添加了相关的约束。

**代码清单 9 `models.py`：向模型添加约束**

```python
# ...
from typing import Optional

class Product(Model):
    __tablename__ = 'products'

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(64), index=True, unique=True)
    manufacturer: Mapped[str] = mapped_column(String(64), index=True)
    year: Mapped[int] = mapped_column(index=True)
    country: Mapped[Optional[str]] = mapped_column(String(32))
    cpu: Mapped[Optional[str]] = mapped_column(String(32))

    def __repr__(self):
        return f'Product({self.id}, "{self.name}")'
```

## 删除 (Deletions)

你在上面已经看到了新对象是如何使用会话的 `add()` 方法被添加到数据库中的，这会将该新对象安排在下一次的提交操作中被保存进数据库。同样，会话也拥有一个 `delete()` 方法。

如果你已经退出了你的 Python 提示符，请重新启动一个并像之前一样初始化它：

```python
>>> from db import Session
>>> from models import Product
>>> session = Session()
```

现在试着删除一个产品：

```python
>>> p = session.get(Product, 23)
>>> session.delete(p)
>>> session.commit()
```

一旦包含了待删除对象的会话被成功提交，这些对象便被彻底移除了并且再也无法被寻回查找到。

```python
>>> p = session.get(Product, 23)
>>> print(p)
None
```

## 练习 (Exercises)

本书的许多章节都包括一份练习列表，以帮助你巩固在本章中获得的知识。所有练习的解答在本书的末尾提供。

在尝试解答这些练习之前，请确保你已经将所有的产品都导入了。如果你对自己是否拥有一份完整的数据库留有疑问，你可以再次运行一次那一段导入脚本：

```text
(venv) $ python import_products.py
```

启动一个 Python 会话并编写可以返回下列这些相关信息的查询语句来吧：

1. 按字母顺序排列的制造年份为 1983 年的前三个产品。
2. 使用“Z80” CPU 或其任何克隆版本的产品。假设所有基于此 CPU 的产品在 `cpu` 列中都包含单词“Z80”。
3. 制造于 1990 年之前、使用“Z80”或“6502” CPU 或其任何克隆版本的产品，按名称的字母顺序排序。
4. 在 20 世纪 80 年代制造过产品的制造商。
5. 名称以字母“T”开头的制造商，按字母顺序排序。
6. 首次和最后一次在克罗地亚（Croatia）制造产品的年份，以及制造的产品数量。
7. 每年制造的产品数量。结果应该从产品数量最多的年份开始，到产品数量最少的年份结束。未制造任何产品的年份无需包括在内。
8. 位于美国的制造商数量（注意，对于这些产品，`country` 字段被设置为 `USA`）。

---

# 一对多关系 (One-To-Many Relationships)

在上一章中，你学习了如何在 `products` 表上执行各种查询。有趣的是，其中一些查询旨在获取产品制造商而不是产品本身，这需要通过对结果进行分组来去除重复项。

在许多情况下，分组是一个很好的解决方案，特别是当使用聚合函数来计算每个组中并未直接存储在数据库中的信息时。然而，在某些情况下，将次要数据与主实体存储在同一张表中而产生的重复是有问题的，因为这可能导致表变得比实际需要的大得多，并且重复数据中的拼写差异可能会导致错误的分组结果。

在本章中，你将学习如何通过使用关系型数据库设计中的一个基本模式——一对多关系，来创建多个相关联的表，从而消除这种重复。

## 何时使用关系 (When to Use a Relationship)

你可能想知道是什么让 `Product` 模型的 `manufacturer` 列成为移动到其自己独立的模型类和数据库表中的良好候选者。这并没有一个确切的答案，只是有些实体直觉上就是一等公民，毫无疑问它们应该是独立的，而另一些则不那么容易被识别出来，可能需要对数据库设计进行一次或多次迭代后，创建单独表的优势才会变得清晰。

举个例子，如果 RetroFun 数据库需要进行扩展以存储客户的订单，没有人会反对将这些订单存储在它们自己独立的表中。但是每个订单都需要客户信息。客户应该在他们自己的表中，还是作为订单的附加列来存储呢？对于极不可能有客户重复下单的业务，你可以考虑将客户详情直接与订单一起存储的简单方法，但对于大多数企业而言，将客户信息单独保存可能会更加方便。数据库设计决策不是绝对的，应该考虑到应用程序的具体需求来做出。

作为一个经验法则，当你发现信息正在被重复存储时，你应该考虑通过添加新表和关系来消除这种重复所带来的好处。就 `manufacturer` 列而言，单独一张表意味着每个公司名称只会存在一次，因此绝不会出现拼写错误影响产品分组的风险。将制造商存放在它们自己的表中，还可以重命名公司名称或添加公司地址和电话号码等其他详情，而所有这些更改只需进行一次，便可立即对所有相关产品生效。

那么 `Product` 模型的其他属性呢？

`country` 列绝对是建立关系的候选对象，因为这一列同样存在国家名称重复的情况。如果希望按国家分组，那么每次输入国家时都必须使用完全相同的拼写才能正确分组。例如，“United States”和“united states”会因为大小写不同而被分到不同的组中。

另一方面，`year` 列仅仅是数字，因此最初看来，消除重复似乎并不能带来显著的改进。而观察许多产品中 `cpu` 字段的内容就会发现，该字段显然是作为描述性文本来编写的，而不是对某个实体的引用，因此它也不是重定位到单独表中的好候选者，至少在保持当前格式的情况下是这样。

在本章中，你将学习如何将制造商移至单独的表中，以及如何在产品和制造商之间建立关系，以保留哪家公司制造了哪个产品的信息。对国家应用类似的更改会带来额外的挑战，这将在下一章中讨论，所以目前只处理制造商。

## 一对多关系实现 (One-To-Many Relationship Implementation)

关系型数据库通过关系来在存储于不同表中的实体之间创建链接。关系主要有两种类型：

* 一对多
* 多对多

关系型数据库文献中还会提到另外两种关系类型：多对一和一对一，它们是一对多类型的特殊形式。

一对多关系描述的是这样一种情况：表 A 和表 B 以某种方式相关联，表 A 中的一个条目可以链接到表 B 中的任意数量的条目，但表 B 中的每个条目最多链接到表 A 中的一个条目。在这种场景下，表 A 是关系中的“一”端，而表 B 是关系中的“多”端。

这种模式符合计算机制造商与其计算机产品之间的关系。一个制造商可以生产许多种计算机型号，而每种计算机型号只由一个制造商制造。所以制造商是“一”，而产品是“多”。

定义关系的第一步是为所涉及的两个实体创建数据库表（或者在使用 SQLAlchemy ORM 时创建模型）。处于当前状态的数据库有一个 `products` 表，现在它还需要一个 `manufacturers` 表。在 `models.py` 底部添加一个 `Manufacturer` 模型来表示制造商：

**代码清单 10 `models.py`：制造商模型**

```python
class Manufacturer(Model):
    __tablename__ = 'manufacturers'

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(64), index=True, unique=True)

    def __repr__(self):
        return f'Manufacturer({self.id}, "{self.name}")'
```

借此，`Product` 模型中的 `manufacturer` 列变为了新 `Manufacturer` 模型类中的 `name`。该类有自己的 `id` 主键，以及一个 `__repr__()` 实现以便在调试时美观地打印出该类的实例。`name` 列带有一个额外的 `unique=True` 选项，为该列添加了一个 UNIQUE 约束，因为在这张表中，每个制造商只会出现一次。

`Product` 的 `manufacturer` 列必须被移除，但是能用什么来替换它呢？为了建立关系，在其位置定义了一个 `manufacturer_id` 列：

**代码清单 11 `models.py`：Product 模型中的制造商外键**

```python
from sqlalchemy import ForeignKey

class Product(Model):
    __tablename__ = 'products'

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(64), index=True, unique=True)
    manufacturer_id: Mapped[int] = mapped_column(
        ForeignKey('manufacturers.id'), index=True)
    year: Mapped[int] = mapped_column(index=True)
    country: Mapped[Optional[str]] = mapped_column(String(32))
    cpu: Mapped[Optional[str]] = mapped_column(String(32))

    def __repr__(self):
        return f'Product({self.id}, "{self.name}")'
```

新的 `manufacturer_id` 列是一个整数，与新 `Manufacturer` 模型的主键类型相匹配。引用另一个表的主键的列称为*外键*（foreign keys），并且会被赋予外键约束。一个值得遵循的良好命名约定是：使用被引用实体的名称加上 `_id` 后缀来命名外键列。

`ForeignKey` 类将外键约束应用于该列。传递给该类的参数表明主键目标是什么，既可以作为列对象（如 `Manufacturer.id`）给出，也可以作为格式为 `'<tablename>.<column>'` 的字符串给出。使用字符串格式可以使用对在文件中稍后才定义的实体的前向引用。

新的 `manufacturer_id` 列具有一个索引，以帮助数据库高效地导航该列。某些数据库会自动索引外键列，但有些则不然，因此最好显式地指明并始终添加索引。它还具有 NOT NULL 约束，这间接是因为该列的类型提示未包含 `Optional`。声明外键不能为空，可以确保不允许存在未链接到制造商的产品。

下面你可以看到具有这种关系的数据库结构的图表。

记住一点会很有用：一对多关系始终遵循这种风格，其中“多”的一端（产品）包含一个引用“一”的一端（制造商）的外键列。

### SQLAlchemy 关系 (SQLAlchemy Relationships)

现在你知道了在关系型数据库中是如何实现一对多关系的了。但你可能会想，现在你必须枯燥地使用这些主键和外键进行导航，并且这很容易出错，其危险程度可能比存在数据重复还要高。

例如，考虑一下应用程序需要做什么才能获取给定产品的制造商。当制造商在 `products` 表中时，你可以非常轻松地获得制造商：

```python
>>> p = session.get(Product, 127)
>>> p
Product(127, "ZX Spectrum")
>>> p.manufacturer
'Sinclair Research'
```

将数据拆分到单独的表中造成了复杂性，因为现在产品只能提供对其 `manufacturer_id` 属性的访问，该属性是一个数字。然后必须使用这个数字从新的 `manufacturers` 表中加载制造商。

幸运的是，SQLAlchemy 的 ORM 模块为关系提供了高级支持，这使得大多数导航外键的工作变得不可见。要访问这些功能，关系中涉及的两个模型类需要有代表这种关系的*关系属性*（relationship attributes）。下面你可以看到如何在 `Product` 和 `Manufacturer` 中定义这些对象。请注意，这些关系对象被添加到每个模型中，而不会更改其任何现有的属性。

**代码清单 12 `models.py`：为一对多关系定义关系对象**

```python
from sqlalchemy.orm import relationship

class Product(Model):
    # ...
    manufacturer: Mapped['Manufacturer'] = relationship(
        back_populates='products')
    # ...

class Manufacturer(Model):
    # ...
    products: Mapped[list['Product']] = relationship(
        back_populates='manufacturer')
    # ...
```

`Product` 类现在有了一个 `manufacturer` 属性，它代表从“多”的一端看到的关系。该属性不是实际存储在数据库中的列；它是 `manufacturer_id` 的一种高级替代品，可以透明地加载相关的模型对象，你很快就会看到这一点。

`Manufacturer` 类的变化也很有趣。该类有一个新的 `products` 属性，代表从“一”的一端看到的同一关系。从这端来看，一个制造商可以有许多相关产品，因此该属性是一个自动用相应产品实例进行填充的列表。

给关系属性指定的类型提示基于与列相同的 `Mapped[x]` 类型，但对于这些关系属性，`x` 是关系另一端的模型类，对于“一”的一端它本身就是类名，或者对于“多”的一端它是一个列表。与之前许多情况一样，类名可以直接给出，也可以作为字符串给出。当需要使用前向引用时，使用字符串通常是防止出错的必要手段。为了保持一致性，你可以选择始终使用字符串。

这两个 `relationship()` 定义具有 `back_populates` 参数，每个参数都设置为另一端的关系属性的名称。这是为了让 SQLAlchemy 明白这两个属性代表了同一关系的两个端点。

如果这些关系看起来令人困惑，请不要担心，一旦你开始使用它们，你会发现它们要容易理解得多。

## 修改后的导入器应用程序 (A Revised Importer Application)

对模型所做的更改意味着需要更新上一章的产品导入器脚本，使其现在能够将制造商导入到它们自己的表中。

下面是更新后的导入器脚本，它仍保存在 `import_products.py` 中。使用的是相同的 CSV 文件。

**代码清单 13 `import_products.py`：从 CSV 文件导入产品和制造商**

```python
import csv
from db import Model, Session, engine
from models import Product, Manufacturer

def main():
    Model.metadata.drop_all(engine)  # warning: this deletes all data!
    Model.metadata.create_all(engine)

    with Session() as session:
        with session.begin():
            with open('products.csv') as f:
                reader = csv.DictReader(f)
                all_manufacturers = {}

                for row in reader:
                    row['year'] = int(row['year'])
                    manufacturer = row.pop('manufacturer')
                    p = Product(**row)

                    if manufacturer not in all_manufacturers:
                        m = Manufacturer(name=manufacturer)
                        session.add(m)
                        all_manufacturers[manufacturer] = m

                    all_manufacturers[manufacturer].products.append(p)

if __name__ == '__main__':
    main()
```

在此版本中，在 CSV 导入的 for 循环之上初始化了一个空的 `all_manufacturers` 字典。对于被处理的 CSV 文件的每一行，在利用该字典中的项目来初始化 `Product` 实例之前，`manufacturer` 字段被先从该行字典中提取出来。这是必要的，因为 `manufacturer` 已不再是 `Product` 模型中的列。

会检查该制造商名称是否存在于 `all_manufacturers` 字典中。如果找不到，则会创建并使用该名称初始化一个新的 `Manufacturer` 对象。新创建的制造商对象会被添加到 SQLAlchemy 会话中以便稍后保存，并且它也被添加到字典中，以便该制造商的后续重复出现能够始终使用同一个实例。

在循环的最后一行，新产品被追加（append）到制造商的 `products` 关系中，其工作方式类似于列表。代表“多”端的 `products` 关系对象具有 `append()` 和 `remove()` 方法，允许应用程序使用熟悉的列表语法从关系中添加或删除对象。SQLAlchemy 会自动将这些操作转换为相应的外键更改。

如果你对细节感兴趣，在 `products` 关系属性上调用 `append()` 实现了两件事：首先，它通过 `manufacturer_id` 外键将制造商链接到产品，这将在会话提交时自动设置；其次，它间接地将新产品包含在了数据库会话中，因为它被之前已经明确添加到会话中的制造商实例引用了。为产品显式调用一次 `session.add(p)` 不会造成任何伤害，但这没有必要。这种当父对象已经在会话中时子对象自动添加到会话中的机制被称为*级联*（cascade）。稍后你将更详细地了解这种级联以及其他几种类型的级联。

当会话块结束时，会话中所有的制造商和产品都会在一个单一的原子操作中保存到数据库中。

准备好尝试这个新导入器了吗？按如下方式运行脚本：

```text
(venv) $ python import_products.py
```

在 `main()` 函数开头的 `drop_all()` 调用将销毁早期版本的 `products` 表，随后 `create_all()` 将根据新模型创建全新的 `products` 和 `manufacturers` 表。

**注意**

每次发生更改时擦除整个数据库略显极端。在现实世界中，每次进行结构更改时，数据库无法承受完全从头开始重新创建的破坏性后果。

在后面的章节中，你将学习如何实现数据库迁移，以更合理的方式管理更改。

如果你愿意，可以随时使用你的数据库管理工具检查新数据库。请注意 `products` 表中的 `manufacturer_id` 列现在是如何包含数字的，以及如何使用这些数字在 `manufacturers` 表中定位制造商。

如果你检查了表结构，你会发现模型类中定义的 `manufacturer` 和 `products` 关系对象在数据库中是不存在的。它们是由 SQLAlchemy 管理的虚拟属性，仅存在于 Python 对象中，因此它们在数据库中没有相应的表示。

## 一对多关系查询 (One-To-Many Relationship Queries)

你可能迫不及待地想看看 SQLAlchemy 关系对象在查询中是如何被使用的了。启动一个 Python shell，导入会话类和模型，并创建一个会话：

```python
>>> from sqlalchemy import select
>>> from db import Session
>>> from models import Product, Manufacturer
>>> session = Session()
```

加载“ZX Spectrum”产品：

```python
>>> p = session.scalar(select(Product).where(Product.name == 'ZX Spectrum'))
>>> p
Product(127, "ZX Spectrum")
```

该产品的制造商是谁？在单表版本中，`p.manufacturer` 会以字符串形式返回该名称。现在有了关系对象而不是字符串列，这个新属性将透明地返回代表关联实体的模型实例。

```python
>>> p.manufacturer
Manufacturer(63, "Sinclair Research")
```

回想一下，该公司的实际字符串名称是存储在模型的 `name` 属性中的。这个名称同样很容易访问：

```python
>>> p.manufacturer.name
'Sinclair Research'
```

这个制造商制造过其他电脑型号吗？这可以通过从制造商端查看该一对多关系来检查，它会返回一个列表：

```python
>>> p.manufacturer.products[Product(125, "ZX80"), Product(126, "ZX81"), Product(127, "ZX Spectrum"),
Product(128, "Sinclair QL")]
```

也可以从一个制造商开始在数据库中进行导航。让我们通过名称找到 Texas Instruments，然后看看它生产的产品列表：

```python
>>> m = session.scalar(
        select(Manufacturer)
        .where(Manufacturer.name == 'Texas Instruments'))
>>> m
Manufacturer(66, "Texas Instruments")
>>> m.products[Product(132, "TI-99/4"), Product(133, "TI-99/4A")]
```

上一章展示的其中一个查询并行返回了产品名称和制造商名称。当这两个实体被定义在同一个表中时，这很容易做到，但现在要这样做就需要结合两张表的信息，关系型数据库将这种操作称为*联接*（join）。执行该操作的查询如下：

```python
>>> q = select(Product.name, Manufacturer.name).join(Product.manufacturer)
>>> session.execute(q).all()[('Acorn Atom', 'Acorn Computers Ltd'), ..., ('GEM 1000', 'GEM')]
```

在此查询中，`select()` 语句指定了来自不同表的两个属性。只要查询中涉及了多个表，SQLAlchemy 就需要知道如何联接这些表，这就是添加 `join()` 子句的原因。当使用 ORM 模块时，传给 `join()` 的参数可以是这两个关系属性中的任意一个，SQLAlchemy 能从中推算出一切。既然两个关系对象通过 `back_populates` 选项被链接起来，一般而言，在 `join()` 子句中给出两个之中的哪一个并不重要。在上面的示例查询中，将 `Product.manufacturer` 传给 `join()` 意味着 `Product` 将位于联接的左侧，而 `Manufacturer` 将位于右侧。如果换成传递 `Manufacturer.products`，那么两侧将会颠倒，但结果是一样的。稍后你将了解到在某些情况下，哪个实体位于联接的左侧和右侧是很重要的。

如果你熟悉在 SQL 中是如何构造联接的，你可能想要打印出该查询，以了解这被转换成了发送给数据库的何种语句：

```python
>>> print(q)
SELECT products.name, manufacturers.name AS name_1
FROM products JOIN manufacturers ON manufacturers.id = products.manufacturer_id
```

在这里你可以体会到，得益于它所掌握的关系知识，SQLAlchemy ORM 是如何自己完成联接条件的定义的。

上一章另一个有趣的查询按字母顺序返回了制造商，以及各自制造的产品数量。现在数据被分割在了两个表中，因此这也需要使用联接：

```python
>>> from sqlalchemy import func
>>> q = (select(
             Manufacturer,
             func.count(Product.id)
         )
         .join(Manufacturer.products)
         .group_by(Manufacturer)
         .order_by(Manufacturer.name))
>>> session.execute(q).all()[(Manufacturer(1, "Acorn Computers Ltd"), 6), (Manufacturer(24, "AGAT"), 1), ...,
(Manufacturer(75, "West Computer AS"), 1)]
```

这并非第一个在每行结果中出现两个值的查询，但这却是第一个在结果中包含了一个模型和另一个非模型的查询。注意在 `select()` 语句中，以及在 `group_by()` 中再次给出的 `Manufacturer` 模型。当 `group_by()` 接收一个模型类作为参数而不是一个单一属性时，分组将由该模型的所有属性组合在一起来完成。如果你对这种分组是如何被转换为 SQL 的感兴趣，你可以看看此查询的 SQL 代码：

```python
>>> print(q)
SELECT manufacturers.id, manufacturers.name, count(*) AS count_1
FROM manufacturers JOIN products ON manufacturers.id = products.manufacturer_id
GROUP BY manufacturers.id, manufacturers.name ORDER BY manufacturers.name
```

希望你能体会到 SQLAlchemy 在极大简化这些查询创建方面所发挥的作用。考虑到即使随着 `manufacturers` 表中列的增加或删除，该查询也将自动进行调整，并且仍然能够将模型作为一个整体进行分组，而无需修改任何查询代码。

## 惰性与急切关系加载 (Lazy vs. Eager Relationships)

你有想过当访问模型类中定义的这些看似神奇的关系属性时，到底发生了什么吗？

窥探数据库活动的一个好方法是在 SQLAlchemy 引擎对象中启用 `echo` 选项。在你的代码编辑器中打开 `db.py` 并向 `create_engine()` 调用中添加 `echo=True`：

```python
engine = create_engine(os.environ['DATABASE_URL'], echo=True)
```

保存更改，然后打开一个新的 Python 会话。再次导入所有必需的组件，并像之前一样获取“Texas Instruments”制造商：

```python
>>> from db import Session
>>> from models import Product, Manufacturer
>>> from sqlalchemy import select
>>> session = Session()
>>> m = session.scalar(
        select(Manufacturer)
        .where(Manufacturer.name == 'Texas Instruments'))
```

就在你使用 `scalar()` 执行查询之后，你将在终端看到一些被记录的活动信息。你可以在下面看到你可能会看到的示例，但请记住，输出可能会根据你使用的数据库而有所不同。

```text
2023-01-03 18:44:32,185 INFO sqlalchemy.engine.Engine select pg_catalog.version()
2023-01-03 18:44:32,185 INFO sqlalchemy.engine.Engine [raw sql] {}
2023-01-03 18:44:32,188 INFO sqlalchemy.engine.Engine select current_schema()
2023-01-03 18:44:32,188 INFO sqlalchemy.engine.Engine [raw sql] {}
2023-01-03 18:44:32,190 INFO sqlalchemy.engine.Engine show standard_conforming_strings
2023-01-03 18:44:32,190 INFO sqlalchemy.engine.Engine [raw sql] {}
2023-01-03 18:44:32,192 INFO sqlalchemy.engine.Engine BEGIN (implicit)
2023-01-03 18:44:32,197 INFO sqlalchemy.engine.Engine SELECT manufacturers.id,
manufacturers.name
FROM manufacturers
WHERE manufacturers.name = %(name_1)s
2023-01-03 18:44:32,197 INFO sqlalchemy.engine.Engine [generated in 0.00019s]
{'name_1': 'Texas Instruments'}
```

所有直到并包括 `BEGIN` 语句的日志行，都是会话初始化的一部分。`SELECT` 语句是 `scalar()` 调用的实际执行，紧随其后的是一个摘要行，显示了该查询中使用的占位符值。

这一切看起来都很棒。现在，当你尝试访问 `m` 或是它的任何直接属性（如 `m.name`）时，系统不会记录额外的数据库活动，因为所有属性都已从查询中加载出来并缓存到了数据库会话中。但是，看看当你尝试访问关系属性 `m.products` 时会发生什么：

```python
>>> m
Manufacturer(66, "Texas Instruments")
>>> m.name
'Texas Instruments'
>>> m.products
```

在这时你将看到有额外的数据库语句出现在了日志中。SQLAlchemy 正在自己运行一条数据库查询，以便能够提供与该制造商相关的产品列表。

```text
2023-01-03 18:46:53,940 INFO sqlalchemy.engine.Engine SELECT products.id AS products_id,
products.name AS products_name, products.manufacturer_id AS products_manufacturer_id,
products.year AS products_year, products.country AS products_country,
products.cpu AS products_cpu
FROM products
WHERE %(param_1)s = products.manufacturer_id
2023-01-03 18:46:53,940 INFO sqlalchemy.engine.Engine [generated in 0.00019s] {'param_1': 66}
```

如果你尝试第二次访问相同的关系，响应将是立即返回的，因为现在结果已经缓存到了数据库会话的上下文中。

在从另一端导航该关系时，可以观察到类似的行为。再次尝试加载“ZX Spectrum”产品：

```python
>>> p = session.get(Product, 127)
```

输出应包含类似如下内容的数据库查询：

```text
2023-01-03 18:50:42,294 INFO sqlalchemy.engine.Engine SELECT products.id AS products_id,
products.name AS products_name, products.manufacturer_id AS products_manufacturer_id,
products.year AS products_year, products.country AS products_country,
products.cpu AS products_cpu
FROM products
WHERE products.id = %(pk_1)s
2023-01-03 18:50:42,294 INFO sqlalchemy.engine.Engine [generated in 0.00022s] {'pk_1': 127}
```

现在你可以访问 `Product` 模型的所有属性了，但 `manufacturer` 关系会触发更多的数据库活动：

```python
>>> p.manufacturer
```

在结果打印到控制台之前，会隐式执行另一条查询：

```text
2023-01-03 18:51:30,151 INFO sqlalchemy.engine.Engine SELECT manufacturers.id AS
manufacturers_id,
manufacturers.name AS manufacturers_name
FROM manufacturers
WHERE manufacturers.id = %(pk_1)s
2023-01-03 18:51:30,151 INFO sqlalchemy.engine.Engine[generated in 0.00020s] {'pk_1': 63}
```

正如你从这些例子中所看到的那样，SQLAlchemy ORM 会记住正在被使用的会话，并且在第一次访问关系属性时，将它自己的查询发送给该会话。

当 SQLAlchemy 以这种方式工作时，这被称为是对关系的“惰性”（lazy）加载。得益于此，应用程序可以忘记这些属性是关系，并将它们当成模型的常规属性一样来使用。

惰性加载关系在原则上听起来很棒，但它有一个缺点。隐式发出数据库查询这一事实可能会让应用程序对其发送给数据库的查询数量失去掌控，并且如果由于过多的隐式查询拖累了数据库服务器，则可能会变得效率低下。

一个关于惰性加载是如何引起麻烦的例子可能大有用处。还记得那个返回每个产品以及其制造商的查询吗？这里再看一遍：

```python
>>> q = select(Product.name, Manufacturer.name).join(Product.manufacturer)
```

这条查询效率非常高，因为单一一次数据库操作就返回了所有的产品和制造商配对。不了解惰性加载影响的开发者可能会决定利用 for 循环中的 `manufacturer` 关系属性，改用不同的方法来检索出相同的数据：

```python
>>> q = select(Product)
>>> for p in session.scalars(q):
...     print(p.name, p.manufacturer.name)
```

乍一看，这似乎是获得相同配对列表的一个既简单又安全的方法，对吧？你能猜出以这种方式生成该列表需要执行多少次数据库查询吗？

在启用了 `echo` 选项的 Python 会话中运行上述的 for 循环，你将会看到大量的数据库查询滚动而过。这个循环实际需要的准确查询次数为：储存在变量 `q` 中的初始查询算作 1 次，加上每个制造商都会触发的 1 次额外的惰性加载查询。

共有 76 个制造商，因此总计数就是 77 次查询，结果却为了得到与之前仅仅用 1 次查询就能获得的完全相同的信息！

### 关系加载器 (Relationships Loaders)

好消息是，SQLAlchemy 提供了一些选项来配置这些关系，并能根据它们的使用方式使其变得更实用和高效。

SQLAlchemy 使用一个关系*加载器*（loader）将一个或多个关联对象带入会话中。默认的加载器，也就是你上面看到的那个，被称为 `select` 加载器。

另一个可用的加载器叫做 `joined`。此加载器通过使用 join 子句扩展主查询，在检索父对象的同时从数据库中读取关联对象。

`select` 加载器是一种“惰性”加载器，因为它针对关联对象的数据库查询被推迟到了关系属性第一次被访问之时。`joined` 加载器则是一种“急切”（eager）加载器，因为关系数据与父对象是同时被请求加载的，不论应用程序到底想不想要它。

如果使用 `joined` 加载器的话，上面的 for 循环示例除了最初的查询外，绝不会发出任何额外的查询。为启用该加载器，可以如下将 `options()` 方法加入至查询当中：

```python
>>> from sqlalchemy.orm import joinedload
>>> q = select(Product).options(joinedload(Product.manufacturer))
```

这是在告诉 SQLAlchemy 覆盖默认的惰性加载行为，并转而使用 `joined` 加载器将 `manufacturer` 关系提取进会话里。你可以随意使用这条查询作为初始查询来试验一下上面的 for 循环看看其不同之处。

除了在每次查询时都明确挑选加载器外，还可以更改该关系使用的默认加载器。这只需通过在 `lazy` 参数中传递所需的加载器名称即可完成。以下演示了怎样配置 `manufacturer` 关系在默认情况去下使用 `joined` 加载器：

```python
class Product(Model):
    # ...
    manufacturer: Mapped['Manufacturer'] = relationship(
        lazy='joined', back_populates='products')
    # ...
```

你可能会感到疑惑，为何关系要使用 `select` 而不是 `joined` 来充当默认加载器，明明后者至少在一些情况下更为高效啊。事实上究竟哪种加载器最棒是很难说得清的，这极大地依赖于应用程序对每一处关系的利用方式。当你确实很明确你需要对关联对象进行访问时，`joined` 加载器十分有用；但在这些对象可能需要也可能不需要的关头，它就不算最好的选择了，因为会有大量的对象被毫无必要地装载进了会话。在面对复杂的查询，或者拥有许多项的关系时，它同样也可能表现欠佳，因为在那种情况下新增联接（join）所引发的成本可能是极其显著的。

让挑选最佳加载器显得更加棘手的是，`select` 与 `joined` 这两者并非仅有的可选方案。下面是一份可供使用的加载器完整列表：

* `select`：惰性发出一条 `select()` 语句，仅在关系属性首次被访问时发生。这是默认行为。作为查询选项（query option），此加载器可以通过 `lazyload()` 函数启用。
* `immediate`：在加载父实体的同时，使用另外一条独立的 `select()` 语句一起加载相关联的实体。`select` 与 `immediate` 之间唯一的区别是，后者会提前就将所有的关系查询发出，而不是在需要时才按需触发。作为查询选项，此加载器可通过 `immediateload()` 函数启用。
* `joined`：在加载父实体的同时加载相关联的实体，这通过将父实体的查询借助一个发往相关联表的联接（join）来延展开来实现。可使用 `joinedload()` 函数显式地将之作为查询内的一项选项启用。
* `subquery`：在加载完父实体后立刻接着加载相关联实体，它是通过单一的一条额外查询完成的，该额外查询将原查询的一份副本（被转换为子查询）与关联表做了联接操作。作为该加载器的查询选项版本是 `subqueryload()` 函数。
* `selectin`：在加载完父实体后立刻接着加载相关联实体，通过一条标明了待加载主键列表并借助 `IN` 运算符的单一额外查询实现。作为查询选项，该加载器可通过 `selectinload()` 选项来开启。
* `write_only`：禁止加载关系。该加载器仅适用于 SQLAlchemy 2.0 及其后续版本，并且仅仅可以被在关系中使用，因此其并不存在与之对应的查询选项版本。这是一个非常关键的加载器，你会在本书的后面部分学习到更多有关它的内容。
* `noload`：某种程度上类似于 `write_only`，只不过灵活性略逊一筹。当使用 SQLAlchemy 1.4 时被推荐用于替代 `write_only`。该加载器的查询选项版本依靠 `noload()` 函数开启。
* `raise` 以及 `raise_on_sql`：当某个关系需要被隐式加载时引发异常的两种略微不同的模式。这些模式能被利用来侦测出试图引发隐式 I/O 动作但是那实际上并不被期望发生时的程序代码。`raiseload()` 便是它的查询选项版本函数。
* `dynamic`：一种与全新 SQLAlchemy 查询 API 并不兼容的老旧遗留加载器，除了要与遗留代码配合外并不应当去触碰它。

可以预见，这当中的很多选项在此时此刻看起来十分的晦涩甚至是毫无道理。随着时间的流逝，以及当你试着和这里面的一些打过交道以后，它们所背负的使命就会变得清晰明了起来。有一个用来减轻掌握如此繁多选项之复杂度的妙招，那便是依据它们将在何时进行关系的加载而去加以分类归纳。研究一下底下的表格：

| 何时 (When) | 加载器 (Loaders) |
| :--- | :--- |
| 惰性加载 (Lazy load) | `select` (默认), `dynamic` (遗留) |
| 急切加载 (Eager load) | `joined`, `selectin`, `subquery`, `immediate` |
| 显式加载 (Explicit load) | `write_only` (SQLAlchemy 2.0 及以上版本), `noload`, `raise`, `raise_on_sql` |

使用这表格，可选的清单将被精简为了三大功能分组，而在每个分组里头的加载器拥有的仅仅不过是落实手法上的分歧罢了，其运转方式基本如出一辙。

究竟要替 `models.py` 中那两份关系敲定哪款充当最完美的默认加载器呢？守着这么个小小的应用，要下这等定论可真不是件容易事儿。如果说数据库服务器因为屡遭诸多碎小关系查询的频频造访受打击从而要去修正这默认惰性加载的方案，那这图的也是能增进一波效能，这也成了个好理由。在这个项目的这早个生命周期节点它压根不算回事，是以理智些的决定就是在此且暂先维持运用 `select` 惰性加载器不变，并把任何未来有可能出现的变更统统压后至日后这两层关系被用到更频繁的时节再说。

## 使用级联删除相关对象 (Deletion of Related Objects with a Cascade)

你已经在上一章中简短地见识过了如何将实体从数据库中删除掉的方法。就一般情形而言，将一对多关系里处于“多”这端的对象进行删除也就是同样的那番套路罢了，也扯不出什么幺蛾子。要想来亲手练练，抓出一个产品再捎带上它的制造商：

```python
>>> p = session.get(Product, 24)
>>> p
Product(24, "Atari 400")
>>> m = p.manufacturer
>>> m
Manufacturer(8, "Atari, Inc.")
```

你现在可以将其产品删除掉了：

```python
>>> session.delete(p)
>>> session.commit()
```

这一切都运作顺畅。但如果要删除制造商的话，这就比较麻烦了。试着执行它并看看到底发生了什么状况：

```python
>>> session.delete(m)
>>> session.commit()
[ traceback omitted ]
sqlalchemy.exc.IntegrityError: (sqlite3.IntegrityError) NOT NULL constraint failed: products.manufacturer_id[SQL: UPDATE products SET manufacturer_id=? WHERE products.id = ?][parameters: ((None, 25), (None, 26), (None, 27), (None, 28), (None, 29), (None, 30))]
(Background on this error at: https://sqlalche.me/e/14/gkpj)
```

如果这家制造商仅仅只有上面的那一份产品遭到了删除的话，那么此次删除其实就能奏效了。然而这家制造商麾下却还有好几个产品，并且这堆产品目前一个个都尚存完好，它们的 `manufacturer_id` 外键也都还纷纷指回到这这一条目上。如果这制造商被除去了的话，附着在这些个产品身上的外键便会随之统统作废掉。SQLAlchemy 察觉了这层隐患并且在删除制造商前企图将被废掉的外键设为 `NULL`。然而由于 `manufacturer_id` 的列定义并不是可选类型的，因此设为 `NULL` 的这番尝试自然以失败告终并带出了上面打印出的报错信息。

**注意**

当比如 `commit` 的操作出现了失败后，会话就会跌入到一个报错状态内去，在它回滚之前是不可以再接着继续使用它的。在配有上下文管理器的时分这倒是不会带来任何算得上重大的灾害情况，缘由就是它在报错后肯定会被回滚并在完结后闭合，但如果换成是在 Python 交互式提示符内用手动的方式管控这会话它那生命周期的话则必须来执行手动的明确显式回滚了。这事儿该怎么做就瞧好这里：

```python
>>> session.rollback()
```

诸如在待删除项上尝试清空外键这样的自动化举动被冠以了名叫“级联”（cascades）的名头，而它也并非仅被限定于只能用在删除这事儿上。还是能举出另外好几种也让 SQLAlchemy 连带把父对象身上引发的动作造成的变故给一并也施展在了在关系之中连着的子对象头上的例子来。去重温重温当时那份产品导入脚本呗，当在建好了一个 `Product` 的实例对象之后，为什么没有显着写明说把它纳入到了会话里面去呢？还不是因为在那之前它爹（也就是那 `Manufacturer` 实例）已然在里头了，由于这父对象入驻进了会话之中致使这也跟着一起就“级联”去了它子对象那一头罢了。

这些个期望出现的级联行为是被定义存在各处关系对象当中的，且大多数情形里这默认的便已算是无上的绝佳标配配置了。而若是去将那些个级联的选项更弦易辙一番，给 `relationship()` 传进调用 `cascade` 这个参数时，只需将以逗号割裂开的那串字串型选项赐给它就好。

**注意**

颇为遗憾的是级联由于其所属乃 SQLAlchemy 中异常盘根错节的繁杂所在，基于此这里的陈述将仅涉及级联最常见的两款部署配置而已。倘若若是你对于单独每一个独立级联选择细枝末节的讯息产生兴趣，敬请移步参阅 SQLAlchemy 官方文档里的级联（Cascades）的章节内容。

这两款在运用上被使唤得最顺的级联配置如下所示列出：

* `'save-update, merge'`：属于默认状态下一套更为偏于保守的级联做派机制，是被强烈极力推崇给绝大部分关系的项。也正就凭它担着默认这个名儿，那就没必要你特地再去为之指明设置这一番项。得着了此等配置之后，只消若是父对象给塞进了会话之中，那么其对应的子对象们亦会一块儿自然而然被归进去的。把在遭遇删除被废掉的外键置上 `NULL` 的这动作机制，本质上来讲则归结于是由于没在此名单之列给那 `delete` 置身的一席地儿这回事上头。
* `'all, delete-orphan'`：作为一项备换替补并且展现出一副更加迅猛的这等激进做派级别的级联式配置，那会把它大多加于了父对象身上的操作手法统通也跟着应之用向它的子对象去，尤其是在对爹予以删除这事上那也会连同一起给到它的子辈删去了。由于光只看字面不免引人有所错判所以这其中的这 `all` 选项确实常引起过阵阵非议之情，不顾这所谓的名称，它是包含了所有一切级联除了那单独的 `delete-orphan` 以外的意思。然而唯独这个 `delete-orphan`，在尽管它双亲此刻都仍在安坐数据库不曾动摇半分的情形中，一旦打关系脱出时化成孤儿也会随之导致子辈去一齐被删将得一干二净。

这个备选的替补性质方案其实反倒会更好的投合匹配到像这产品们和其那些这等制造商相伴维系的层面上头。经过此次变故的变更以后，待只要制造商遭到被删除了的情况后，其所有那连连相伴一块的产品必然统通要遭受到被一块删减去了的结局。而下面的方式是用来演示应当怎么对于关系来重构再去行之有道出这种风范作为：

**代码清单 14 `models.py`：更改产品到制造商关系的级联选项**

```python
class Manufacturer(Model):
    # ...
    products: Mapped[list['Product']] = relationship(
        cascade='all, delete-orphan', back_populates='manufacturer')
    # ...
```

把这一修改好的保存了后，接去开启上一段新的这 Python 会话以便将再次地再去尝试来对于这个制造商执行了删去了的操作（假设你是并不想要去继续接着在这些你开出来的会话内看什么所谓的 SQL 那些个日志的情况下，那是可以从 `db.py` 这个文件里头把有着 `echo=True` 那选项完全去移除了也都没关系的）。

```python
>>> from db import Session
>>> from models import Product, Manufacturer
>>> session = Session()
>>> m = session.get(Manufacturer, 8)
>>> m
Manufacturer(8, "Atari, Inc.")
>>> session.delete(m)
>>> session.commit()
```

此时你要再次地向其产品的这份总列单的去发起了寻查的话，你也必将找得出从前凡是全依附这叫所删了去的名为 Atari, Inc. 的厂家的诸多这等的产品们现早全无留存一块随那并被一并去抹去了。

### 分离相关对象 (Detaching Related Objects)

有时必须删除两个对象之间的关系，而不删除对象本身。这可以被视为一种“分离”（detach）操作，它打破了两个对象之间的链接。

对于一对多关系，有两种方法可以分离两个相关的对象，具体取决于从哪一端执行此操作。当从“一”这端执行操作时，关系对象以类似于列表的格式呈现“多”这一端的所有相关对象。在这种情况下，可以使用关系对象上的 `remove()` 方法来移除元素，遵循熟悉的列表语义。

下一个例子获取了一个产品及其制造商，然后解除了它们的链接：

```python
>>> p = session.get(Product, 1)
>>> p
Product(1, "Acorn Atom")
>>> m = p.manufacturer
>>> m
Manufacturer(1, "Acorn Computers Ltd")
>>> m.products.remove(p)
>>> session.commit()
```

会话提交之后，该产品便不再链接到制造商了。但这产生了意外的后果。如果你现在试图再次获取该产品，会发现它不在了：

```python
>>> p = session.get(Product, 1)
>>> print(p)
None
```

回想一下，`products` 关系对象使用的级联选项经过了更改，以确保产品随着制造商被一起删除。该关系中包含的 `delete-orphan` 级联选项涵盖了产品成为“孤儿”的情形，它规定被孤立的对象也应该被删除。

如果没有使用 `delete-orphan` 会发生什么？那时 SQLAlchemy 会将产品中的 `manufacturer_id` 外键设置为 `None`，以此打破与父对象的链接。但是该列不接受空值，所以最终会导致提交操作失败，并且关系的链接不会被移除。

对于允许“多”这端对象处于孤立状态的一对多关系来说，外键列必须通过添加 `Optional` 类型提示来配置为可空（nullable），这能防止出现上述错误。

从“多”的一端分离一对多关系同样起作用：

```python
>>> p = session.get(Product, 2)
>>> p
Product(2, "BBC Micro")
>>> p.manufacturer = None
>>> session.commit()
```

当从产品端操作时，关系是通过将父对象设置为 `None` 来打破的。然而，针对这种特定关系，由于关系对象或外键列中并没有使用 `Optional` 类型提示，所以孤立产品是不被允许的，因此这一操作会引发另一次 SQLAlchemy 的错误。

## 练习 (Exercises)

现在你有机会练习一些一对多关系查询了。在开始之前，运行 `import_products.py` 脚本来还原你可能删除了的任何产品或制造商。然后打开 Python 会话，编写查询以返回：

1. 由 IBM 和 Texas Instruments（德州仪器）制造的产品列表。
2. 在巴西 (Brazil) 运营的制造商。
3. 拥有名称中带“Research”一词的制造商的产品。
4. 制造过基于 Z80 CPU 及其任何克隆版本产品的制造商。
5. 制造的产品并非基于 6502 CPU 或其任何克隆版本的制造商。
6. 制造商及其首款产品上市的年份，按该年份排序。
7. 在目录中有 3 到 5 款产品的制造商。
8. 运营超过 5 年的制造商。

---

# 多对多关系 (Many-To-Many Relationships)

延续关于关系的主题，本章专门探讨多对多（many-to-many）类型，顾名思义，当无法将任何一方明确为“一”的一端时，就会使用这种类型。

在本章中，你将学习如何在 `products` 表和一个新的 `countries` 表之间实现多对多关系。

## 什么是多对多关系？(What Is a Many-To-Many Relationship?)

理解多对多关系用途的最佳方法是通过一个实际的例子。启动一个 Python shell，并获取一个国家列表，使用 `distinct()` 子句去除重复项。操作方法如下：

```python
>>> from db import Session
>>> from models import Product
>>> from sqlalchemy import select
>>> session = Session()
>>> q = select(Product.country).order_by(Product.country).distinct()
>>> session.scalars(q).all()['Australia', 'Belgium', 'Brazil', 'Bulgaria', 'China', 'Croatia', 'Czechoslovakia',
'East Germany', 'France', 'Germany', 'Hong Kong', 'Hungary', 'Japan', 'Netherlands',
'New Zealand', 'Norway', 'Portugal', 'Portugal/Poland', 'Romania', 'Serbia', 'Sweden',
'Taiwan', 'UK', 'USA', 'USA/UK/Portugal', 'USSR']
```

浏览这个国家列表，你可能会发现两个有问题的条目。似乎有些产品是由美国、英国和葡萄牙联合制造的，而另一些是由葡萄牙和波兰制造的。从这两个情况来看，现在 CSV 数据文件中 `country` 列的格式似乎应该被解析为由斜杠分隔的国家列表，而不是单个国家。

这带来了一个新的挑战，因为有些产品需要与一个国家列表相关联，而大多数国家也很可能有一个相关联的产品列表。

在标准的一对多关系中，“多”的一端会添加一个指向“一”这一端的外键，这就足以建立关系了。当试图在产品和国家之间建立关系时，在 `products` 表中添加指向新的 `countries` 表的外键是行不通的，因为那只允许每个产品链接到单个国家。而在 `countries` 表中添加指向产品的外键也同样行不通，因为那将限制每个国家只能与单一产品相关联。

似乎在多对多关系中，根本没有地方可以插入外键，对吧？

## 多对多关系如何工作 (How Many-To-Many Relationships Work)

能够实现多对多关系的诀窍需要一些打破常规的思维。为了完全表示这些复杂的关系，需要的不是单一的一个一对多关系，而是两个一对多关系。

由于不可能在两个表之间建立直接的多对多关系，因此添加了第三个表，称为*联接表*（join table）。然后，每一端都建立一个指向该联接表的一对多关系，这意味着引用这两个表的外键都被添加到了联接表中。下面是添加了产品和国家之间多对多关系的数据库结构图。

在这里，`products_countries` 表就是联接表，它记录了每一对相关联的产品和国家的外键。联接表的一个常见命名约定是使用构成该关系的两个实体的名称。

举个例子，对于由三个国家联合制造的产品，联接表中将会有三个条目，它们的 `product_id` 外键都指向该产品，同时每个条目的 `country_id` 分别指向这三个国家之一。从另一端来看，对于一个制造了七款产品的国家，联接表中将会有对应数量（七个）的条目，其 `country_id` 指向该国家，而每个条目都将其链接到这七款产品之一。

## 简单的多对多关系实现 (A Simple Many-To-Many Relationship Implementation)

在多对多关系的联接表中管理所有的外键可能看起来像是一场噩梦，但这里 SQLAlchemy 再次包揽了大部分的艰苦工作。

实现这种关系的第一步是创建联接表。由于这个表将由 SQLAlchemy 进行管理，因此 SQLAlchemy 声明性基类提供的所有行为都是不必要的。相反，可以使用 SQLAlchemy Core 中的 `Table` 类来创建此表。为了方便在 `Product` 模型以及尚未创建的 `Country` 模型中引用此表，应该将该联接表添加到 `models.py` 中模型类的上方。

**代码清单 15 `models.py`：产品和国家联接表**

```python
from sqlalchemy import Table, Column

ProductCountry = Table(
    'products_countries',
    Model.metadata,
    Column('product_id', ForeignKey('products.id'), primary_key=True,
           nullable=False),
    Column('country_id', ForeignKey('countries.id'), primary_key=True,
           nullable=False),
)
```

`Table` 构造函数将表名作为第一个参数，后跟数据库元数据实例。其余参数是对应外键的两个 `Column` 实例。因为表直接使用 `Column()` 构造函数而不是类型提示，所以添加了 `nullable=False` 选项，以使这些列的值成为必填项。

与其他从模型派生出来的表不同，这个表没有 `id` 主键，而是将这两个外键声明为主键。当多个列被指定为主键时，SQLAlchemy 会创建一个*复合主键*（composite primary key）。根据定义，主键必须是唯一的，因此对于这种关系，联接表将不允许出现两行具有完全相同外键值的情况。

更新后的 `Product` 模型和新的 `Country` 模型如下所示：

**代码清单 16 `models.py`：产品和国家之间的多对多关系**

```python
class Product(Model):
    __tablename__ = 'products'

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(64), index=True, unique=True)
    manufacturer_id: Mapped[int] = mapped_column(
        ForeignKey('manufacturers.id'), index=True)
    year: Mapped[int] = mapped_column(index=True)
    cpu: Mapped[Optional[str]] = mapped_column(String(32))

    manufacturer: Mapped['Manufacturer'] = relationship(
        back_populates='products')
    countries: Mapped[list['Country']] = relationship(
        secondary=ProductCountry, back_populates='products')

    def __repr__(self):
        return f'Product({self.id}, "{self.name}")'

class Country(Model):
    __tablename__ = 'countries'

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(32), index=True, unique=True)

    products: Mapped[list['Product']] = relationship(
        secondary=ProductCountry, back_populates='countries')

    def __repr__(self):
        return f'Country({self.id}, "{self.name}")'
```

`Product` 模型中有两处更改。`country` 列已被删除，因为现在国家将被存储在一张单独的表中。

此外，与表示一对多关系的 `manufacturer` 属性类似，这里添加了一个 `countries` 关系属性以访问多对多关系另一端的实体，其语义与列表相似。

传给 `relationship()` 的 `secondary` 参数告诉 SQLAlchemy 该关系由一个二级表（即联接表）支持。请注意，这里直接通过变量名引用了联接表，所以它必须定义在模型类之上。`secondary` 选项将关系配置为多对多工作模式，SQLAlchemy 会根据需要自动在联接表中添加和删除项目。

新的 `Country` 模型与 `Manufacturer` 模型非常相似，仅包含一个主键和一个 `name` 属性。该模型上的 `products` 关系表示多对多关系的反向视图，它也在 `secondary` 参数中用联接表进行了初始化。

像以前一样，两个关系中的 `back_populates` 选项相互引用，以便 SQLAlchemy 知道它们是同一关系的两个端点。

## 产品导入器脚本更新 (Product Importer Script Updates)

现在是时候再次更新产品导入器脚本了，以便将国家作为链接到产品的独立实体正确存储。更新后的脚本如下所示。

**代码清单 17 `import_products.py`：从 CSV 文件导入产品、制造商和国家**

```python
import csv
from db import Model, Session, engine
from models import Product, Manufacturer, Country

def main():
    Model.metadata.drop_all(engine)  # warning: this deletes all data!
    Model.metadata.create_all(engine)

    with Session() as session:
        with session.begin():
            with open('products.csv') as f:
                reader = csv.DictReader(f)
                all_manufacturers = {}
                all_countries = {}

                for row in reader:
                    row['year'] = int(row['year'])

                    manufacturer = row.pop('manufacturer')
                    countries = row.pop('country').split('/')
                    p = Product(**row)

                    if manufacturer not in all_manufacturers:
                        m = Manufacturer(name=manufacturer)
                        session.add(m)
                        all_manufacturers[manufacturer] = m
                    all_manufacturers[manufacturer].products.append(p)

                    for country in countries:
                        if country not in all_countries:
                            c = Country(name=country)
                            session.add(c)
                            all_countries[country] = c
                        all_countries[country].products.append(p)

if __name__ == '__main__':
    main()
```

`main()` 函数仍然执行 `drop_all()` 紧接着 `create_all()` 作为重置数据库的快捷方式，但请记住，数据库中的表越多，通过从头开始重新创建整个数据库来进行更改就越不可行。很快你将了解如何使用数据库迁移脚本来改进这一点。

遵循与导入制造商类似的模式，现在也有了一个 `all_countries` 字典，它将维护被添加的 `Country` 实例。

在此版本中，为 CSV 文件的每一行导入的 `row` 字典中的 `manufacturer` 和 `country` 属性都被移除了。`row` 中剩余的项被用来初始化 `Product` 实例。

提取 `countries` 属性的方式有些不寻常。代码并没有存储该字段的字符串值，而是使用 `split('/')` 将字符串转换为一个国家名称列表。回想一下，当一个产品属于多个国家/地区时，CSV 文件使用 `/` 作为分隔符。

在创建了 `Product` 实例和制造商之后，代码会遍历该产品所属的国家列表，并通过在 `Country` 模型的 `products` 关系上使用熟悉的 `append()` 方法，将该产品添加到各个国家中。需要注意的是，鉴于这是一个多对多关系，有两种等效的方法可以将产品与国家链接起来。在上面的脚本中，产品被追加到了国家：

```python
all_countries[country].products.append(p)
```

如果你愿意，也可以从另一端链接这两个实体，方法是将国家追加到产品中：

```python
p.countries.append(all_countries[country])
```

无论哪种方式，这都会告诉 SQLAlchemy 在联接表中添加一个包含这两个实体外键的条目。

## 多对多关系查询 (Many-To-Many Relationship Queries)

你肯定能猜到，分别添加到 `Country` 和 `Product` 模型中的 `products` 和 `countries` 关系对象，也简化了查询中多对多关系的使用。

为了尝试一些查询，首先启动一个 Python 会话并导入所需的组件：

```python
>>> from db import Session
>>> from models import Product, Manufacturer, Country
>>> from sqlalchemy import select, func
>>> session = Session()
```

以下是获取一个产品及其所属国家的方法：

```python
>>> p = session.scalar(
        select(Product)
        .where(Product.name == 'Timex Sinclair 1000'))
>>> p
Product(138, "Timex Sinclair 1000")
>>> p.countries[Country(1, "UK"), Country(3, "USA"), Country(22, "Portugal")]
```

在这里，`countries` 关系使用的是默认的惰性加载器，因此在首次访问该属性时，它会隐式运行一个查询来获取国家列表。

类似地，国家也可以报告其名下的产品：

```python
>>> c = session.scalar(
        select(Country)
        .where(Country.name == 'Portugal'))
>>> c
Country(22, "Portugal")
>>> c.products[Product(138, "Timex Sinclair 1000"), Product(139, "Timex Sinclair 1500"),
Product(140, "Timex Sinclair 2048"), Product(141, "Timex Computer 2048"),
Product(142, "Timex Computer 2068"), Product(143, "Komputer 2086")]
```

接下来看一些更复杂的查询，下面这个查询会返回所有属于多个国家的产品，以及每个产品关联的国家数量：

```python
>>> country_count = func.count(Country.id).label(None)
>>> q = (select(Product, country_count)
         .join(Product.countries)
         .group_by(Product)
         .having(country_count >= 2)
         .order_by(Product.name))
>>> session.execute(q).all()[(Product(143, "Komputer 2086"), 2), (Product(142, "Timex Computer 2068"), 3),
(Product(138, "Timex Sinclair 1000"), 3), (Product(139, "Timex Sinclair 1500"), 3),
(Product(140, "Timex Sinclair 2048"), 3)]
```

这个查询使用了与你在处理制造商一对多关系时学到的类似技术。查询在每个结果行中返回两个值：产品对象和国家数量。后者是用一个标签创建并存储在 `country_count` 变量中的，这样它就可以在 `select()` 和 `having()` 子句中被使用而无需重复编写表达式。

为了统计国家数量，必须将产品与国家进行联接。按产品对这些结果进行分组会将结果折叠回每行一个产品，但现在的第二个结果项运行了 `count()` 聚合函数，并用数量替换了国家列表。`having()` 子句对分组后的结果进行过滤，只留下那些拥有两个或更多国家的产品。

这个查询中的 `join()` 方法很有趣，因为多对多关系不能通过单一的联接来查询。事实上，在 SQL 中不可能直接联接 `products` 表和 `countries` 表，因为它们之间没有可以使用的共同属性。

在现实中，多对多关系需要分为两步的联接。首先 `products` 表与 `products_countries` 联接表进行联接，然后 `products_countries` 再与 `countries` 表进行联接。SQLAlchemy 在这里做了一些幕后工作来使这个 `join` 正常运作。

如果你对内部机制感到好奇，在下面你可以看到由该查询生成的 SQL 代码，其中包含了多对多关系所需的两个 JOIN：

```python
>>> print(q)
SELECT products.id, products.name, products.manufacturer_id, products.year, products.cpu,
count(*) AS count_1
FROM products
JOIN products_countries AS products_countries_1 ON products.id =
products_countries_1.product_id
JOIN countries ON countries.id = products_countries_1.country_id
GROUP BY products.id, products.name, products.manufacturer_id, products.year, products.cpu
HAVING count(*) >= :param_1 ORDER BY products.name
```

一对多和多对多关系可以一起使用，这为更有趣的查询打开了大门。下一个查询获取在英国（UK）运营的制造商列表：

```python
>>> q = (select(Manufacturer)
         .join(Manufacturer.products)
         .join(Product.countries)
         .where(Country.name == 'UK')
         .order_by(Manufacturer.name)
         .distinct())
>>> session.scalars(q).all()[Manufacturer(1, "Acorn Computers Ltd"), Manufacturer(2, "Amstrad"), ...,
Manufacturer(70, "Timex Sinclair")]
```

这个查询的目的是返回一个制造商列表，因此它是唯一一个被添加到 `select()` 语句中的模型。但是该查询需要访问国家信息，而国家与制造商之间没有直接联系。唯一的解决方案是沿着可用的关系进行导航，直到建立连接。在这种情况中，首先将制造商与其产品进行联接，然后将产品与其国家进行联接。这种链式联接的结果是，查询现在可以访问所有有效的（制造商、产品、国家）三元组，并且可以对其中的任何一项添加过滤条件，例如仅保留国家为 UK 的三元组。

在这种情况下，`distinct()` 子句是必要的，因为在那些国家设为 UK 的三元组中，有许多会拥有相同的制造商。除非另有指示，否则数据库将把它们全部作为行返回，从而导致重复的结果。

分组功能同样适用于关系链。下一个查询获取在不止一个国家运营的制造商列表，以及其覆盖的国家数量：

```python
>>> country_count = func.count(Country.id.distinct()).label(None)
>>> q = (select(Manufacturer, country_count)
         .join(Manufacturer.products)
         .join(Product.countries)
         .group_by(Manufacturer)
         .having(country_count >= 2))
>>> session.execute(q).all()
[(Manufacturer(70, "Timex Sinclair"), 4)]
```

在此用例中，`country_count` 的聚合需要扩展一个 `distinct()` 子句，因为简单的行计数会包含由联接操作产生的重复条目。

如果你不明白为什么联接会产生重复，一个例子应该有助于澄清这一点。假设 Acme 公司有两个产品 A 和 B，均在美国（USA）制造。上述查询中使用的链式联接将为该公司生成以下三元组：

| Manufacturer | Product | Country |
| :--- | :--- | :--- |
| Acme | A | USA |
| Acme | B | USA |

查询中的 `group_by(Manufacturer)` 子句会导致这两行合并为一行，因为它们的制造商都是 Acme。如果将普通的 `func.count()` 函数作为查询中的第二个值，它将计算被合并的行数，在这个例子中是 2，尽管实际上涉及的只有一个国家。而 `distinct()` 子句则要求数据库在计算计数时去除重复项。

## 从多对多关系中删除 (Deleting From Many-To-Many Relationships)

配置了 `secondary` 选项的多对多关系有一个优势：SQLAlchemy 会包揽联接表上的所有维护工作，而这同样延伸到了删除操作。当一个实体被删除时，SQLAlchemy 会在关系的另一端找到所有链接到它的实体，并移除这些链接。

以下示例删除了一个国家，这使得该国家自动从将其列出的产品中消失：

```python
>>> c = session.get(Country, 22)
>>> c
Country(22, "Portugal")
>>> p = session.get(Product, 138)
>>> p
Product(138, "Timex Sinclair 1000")
>>> p.countries[Country(1, "UK"), Country(3, "USA"), Country(22, "Portugal")]
>>> session.delete(c)
>>> session.commit()
>>> p.countries
[Country(1, "UK"), Country(3, "USA")]
```

也可以分离通过多对多关系连接的实体，而不必删除任何实体本身。可以使用列表语义从关系的任一端发出分离操作：

```python
>>> c = session.get(Country, 1)
>>> c
Country(1, "UK")
>>> p = session.get(Product, 138)
>>> p
Product(138, "Timex Sinclair 1000")
>>> p.countries
[Country(1, "UK"), Country(3, "USA")]
>>> c in p.countries
True
>>> p.countries.remove(c)
>>> session.commit()
>>> p.countries[Country(3, "USA")]
>>> c in p.countries
False
```

上面的示例从产品中删除了一个国家。通过从国家中删除该产品也可以获得相同的结果：

```python
>>> c.products.remove(p)
```

制造商及其产品之间的一对多关系配置了一个不可为空的外键，强制所有产品都必须链接一个制造商，这实际上使得没有制造商的产品不可能存在。而对于多对多关系，没有自动的方法可以强制每个实体至少拥有一条指向另一端实体的链接。下面的示例移除了与某产品关联的唯一一个国家，使该产品不再有任何相关联的国家：

```python
>>> c = session.get(Country, 1)
>>> c
Country(1, "UK")
>>> p = session.get(Product, 1)
>>> p
Product(1, "Acorn Atom")
>>> p.countries[Country(1, "UK")]
>>> c.products.remove(p)
>>> session.commit()
>>> p.countries[]
```

对于期望始终至少有一个链接实体的多对多关系，应用程序必须手动执行验证检查，并防止最后一条链接被移除。

## 数据库迁移 (Database Migrations)

接下来的几章将引入更多的表和关系。在增加数据库的复杂性之前，最好是建立一个稳健的更新机制，因为到目前为止使用的 `drop_all()` 和 `create_all()` 函数存在很大局限性：它们要求重新导入所有数据。

### Alembic 简介 (Introduction to Alembic)

在本节中，你将学习如何使用 Alembic——它是 SQLAlchemy 家族中的数据库迁移工具。使用 pip 在你的虚拟环境中安装此包：

```text
(venv) $ pip install alembic
```

在项目中启用数据库迁移的第一步是使用 `alembic init` 命令创建一个迁移仓库（migration repository）：

```text
(venv) $ alembic init migrations
```

`migrations` 参数是在项目目录下创建的子目录名称，数据库迁移脚本将存储在此处。除了该子目录外，还会在项目目录中生成一个 `alembic.ini` 文件。对于处于版本控制之下的项目，`alembic.ini` 文件以及 `migrations` 子目录的全部内容都应该被视为源代码，并随应用程序的源文件一起维护。

由 `alembic init` 命令创建的文件最初并不知道项目正在使用什么数据库。要将 Alembic 指向项目的数据库，需要进行一些简单的配置修改。

实现这一点的方法不止一种，但对于 RetroFun 项目，最方便的选项是编辑位于 `migrations` 目录内的 `env.py` 文件。

在你的代码编辑器中打开 `migrations/env.py`。在文件顶部，从 `db.py` 中导入 `engine` 和 `Model`，并导入模型：

**代码清单 18 `migrations/env.py`：导入 Model 和 engine**

```python
from db import Model, engine
import models
```

然后找到下面这行代码：

```python
target_metadata = None
```

用以下代码替换该行：

**代码清单 19 `migrations/env.py`：在 Alembic 中配置项目的数据库**

```python
target_metadata = Model.metadata
config.set_main_option("sqlalchemy.url", engine.url.render_as_string(
    hide_password=False))
```

`target_metadata` 变量是 Alembic 期望获取应用程序所用元数据实例的地方。对于 SQLAlchemy ORM，该实例作为 `Model` 声明性基类的 `metadata` 属性而存在。

第二行代码为 Alembic 配置对象中的 `sqlalchemy.url` 选项插入了一个值。该选项是 Alembic 获取数据库 URL 的地方。由于应用程序使用此 URL 创建了一个引擎实例，因此最方便的方法（虽然可能不是最高效的）是从该对象获取 URL。

如果打开 `alembic.ini` 文件，你会发现相同的 `sqlalchemy.url` 选项被初始化为了一个占位符 URL。如果你愿意，可以将 URL 填入这个文件中，而不是在 `env.py` 中通过 `config.set_main_option()` 来编辑它。这两种做法设置的是同一个配置变量，但是如上所示在 `env.py` 中设置的好处是，数据库 URL 不需要写在两个不同的地方。

还有一项更改要做，这在使用 SQLite 数据库时非常重要。向下滚动 `env.py`，直到找到位于文件末尾附近的 `run_migrations_online()` 函数。该函数执行了一个如下所示的 `context.configure()` 函数调用：

```python
        context.configure(
            connection=connection, target_metadata=target_metadata
        )
```

此调用可用于配置 Alembic，特别是其迁移生成器。下面显示的更改启用了 `render_as_batch` 选项。

**代码清单 20 `migrations/env.py`：配置迁移生成器**

```python
        context.configure(
            connection=connection, target_metadata=target_metadata,
            render_as_batch=True,
        )
```

`render_as_batch` 选项是解决 SQLite 数据库的迁移限制所必需的。当启用此选项时，如果在 SQLite 数据库上请求了一个不受支持的迁移操作，Alembic 将透明地创建一个带有此变更的新表，将所有数据移至新表，并最终删除过时的旧表。对于其他数据库，该选项不会产生任何影响，因此一并启用它也无妨，但如果你喜欢，省略它也是可以的。

你可能已经注意到，添加到 `env.py` 顶部附近的 `import models` 语句似乎是不必要的，因为没有任何一个模型类被直接引用了。如果你正在使用代码检查工具，它很可能会将这个导入标记为冗余项。但无论你的代码检查工具怎么提示你，这条 import 语句都必须保留在文件中。SQLAlchemy 只有在模型被导入时才能了解到你的应用程序中的模型信息。如果没有导入模型，那么这些模型将不会存在于 Python 进程的内存中，SQLAlchemy 和 Alembic 就无从得知它们的存在。

### 创建迁移脚本 (Create a Migration Script)

Alembic 使用迁移脚本（migration scripts）的概念来跟踪对数据库所做的更改。迁移脚本包含对实时数据库进行更改而无需删除任何表或数据的 Python 代码。

准备好生成你的第一次数据库迁移了吗？Alembic 可以通过对比模型类与其相应的数据库表来自动生成一份迁移脚本。例如，如果模型类引用的表在数据库中不存在，Alembic 就会断定这是一个需要在数据库中创建的新表，其表结构将匹配模型类中的定义。如果数据库中存在一张表，但应用程序中没有任何模型类引用它，那么它就会判定必须删除这张表，并在迁移脚本中生成执行此操作的代码。生成的迁移脚本的目标始终是在数据库中进行任何必要的更改，使其能够反映模型的当前状态。

为了生成初始的迁移，必须确保数据库是完全为空的，因为这样才能使 Alembic 生成一个创建 `products`、`manufacturers`、`countries` 和 `products_countries` 等表的迁移。打开一个 Python shell，最后一次调用 `drop_all()` 函数：

```python
>>> from db import Model, engine
>>> import models
>>> Model.metadata.drop_all(engine)
```

在上述代码中包含 `import models` 这一行，原因与在 `env.py` 脚本中包含它的理由相同，即为了让 SQLAlchemy 知道都有哪些模型。

运行上述语句之后，数据库将变得完全空荡荡。现在，你可以使用以下命令生成第一份数据库迁移脚本了：

```text
(venv) $ alembic revision --autogenerate -m "products, manufacturers, countries"
```

Alembic 将向终端打印一些日志，以表明它检测到了新表和新索引。然后在底部，它将显示生成的迁移脚本的名称，其格式为 `{code}_products_manufacturers_countries.py`，其中 `{code}` 是标识该迁移的唯一代码。名称的其余部分由 `-m` 选项中给出的描述创建而来。

生成的迁移脚本是一个 Python 模块，其中包含两个函数 `upgrade()` 和 `downgrade()`。`upgrade()` 函数负责应用更改以使数据库匹配模型状态，而 `downgrade()` 函数则负责还原这些更改。每个迁移脚本都会具备这两个函数，从而使 Alembic 可以通过按正确顺序调用相应的函数来进行一系列升级（chain of upgrades）或一系列降级（chain of downgrades）。

**注意**

Alembic 用来自动生成迁移脚本的方法非常方便，但并非万无一失，因此最好始终审查一下自动生成的脚本，以确保其准确无误。

### 数据库升级 (Database Upgrade)

`alembic revision` 命令只是创建了迁移脚本，并没有执行脚本。此时 RetroFun 数据库仍是空的。下一条命令用于运行迁移脚本：

```text
(venv) $ alembic upgrade head
```

使用此命令，`upgrade()` 函数中的更改将会在配置好的数据库上被执行，现在所有的表和索引都已创建好，效果类似于 `create_all()` 函数，但这采用的是一种更稳健的解决方案，且能够在日后进行局部增量的修改。

`alembic` 命令拥有许多子命令，包括用于撤销数据库迁移的 `downgrade`，显示数据库当前处于哪个迁移版本的 `current`，查看迁移列表的 `history` 等。欢迎查阅 Alembic 官方文档以了解更多信息。

### 支持迁移的产品导入器 (A Migration-Aware Product Importer)

数据库迁移对应用程序希望在表中存储的数据一无所知，因此它创建的所有表里面都没有任何数据。现在可以使用 `import_products.py` 脚本来插入产品、制造商和国家，但 `main()` 函数开头对 `drop_all()` 和 `create_all()` 的函数调用需要被移除，因为这会与现已接管创建和维护数据库结构职责的 Alembic 产生冲突。

现在，导入器脚本不再直接删除并重新建表，而是尝试删除所有表中的所有行，以便它可以再次从 CSV 文件中将它们导入。下面是更新后的脚本：

**代码清单 21 `import_products.py`：不重建表导入数据**

```python
import csv
from sqlalchemy import delete
from db import Session
from models import Product, Manufacturer, Country, ProductCountry

def main():
    with Session() as session:
        with session.begin():
            session.execute(delete(ProductCountry))
            session.execute(delete(Product))
            session.execute(delete(Manufacturer))
            session.execute(delete(Country))

    with Session() as session:
        with session.begin():
            with open('products.csv') as f:
                reader = csv.DictReader(f)
                all_manufacturers = {}
                all_countries = {}

                for row in reader:
                    row['year'] = int(row['year'])

                    manufacturer = row.pop('manufacturer')
                    countries = row.pop('country').split('/')
                    p = Product(**row)

                    if manufacturer not in all_manufacturers:
                        m = Manufacturer(name=manufacturer)
                        session.add(m)
                        all_manufacturers[manufacturer] = m
                    all_manufacturers[manufacturer].products.append(p)

                    for country in countries:
                        if country not in all_countries:
                            c = Country(name=country)
                            session.add(c)
                            all_countries[country] = c
                        all_countries[country].products.append(p)

if __name__ == '__main__':
    main()
```

`main()` 函数中的第一个会话块利用了 SQLAlchemy 中的 `delete()` 函数，将 `products`、`manufacturers`、`countries` 表以及 `products_countries` 联接表中的所有实体悉数删除。脚本的其余部分与上一版本相比没有发生变化。

你现在可以运行导入器脚本，最后一次加载 CSV 数据了：

```text
(venv) $ python import_products.py
```

## 练习 (Exercises)

准备好自己编写一些查询了吗？编写可生成以下结果的查询：

1. 在英国 (UK) 或美国 (USA) 制造的产品。
2. 不是在英国或美国制造的产品。由英国和/或美国与其他国家联合制造的产品应当被包含在查询结果中。
3. 拥有基于 Z80 CPU 或其任何克隆版本产品的国家。
4. 拥有 20 世纪 70 年代制造的产品的国家，按字母顺序排列。
5. 拥有产品数量最多的 5 个国家。如果存在并列情况，查询应按字母顺序挑选国家。
6. 在英国或美国拥有 3 款以上产品的制造商。
7. 在超过一个国家拥有产品的制造商。
8. 由英国和美国联合制造的产品。

---




# 高级多对多关系 (Advanced Many-To-Many Relationships)

你现在已经学习了关系型数据库中使用的各项设计模块。然而，有时候必须对这些构建模块进行一些“微调”，才能实现预期的目标。本章专门探讨一种非常实用的多对多关系变体。

## 带有附加数据的多对多关系 (Many-To-Many Relationships with Additional Data)

在本节中，你将向 RetroFun 数据库中添加订单子系统，其中包括客户（customers）和订单（orders）。下图展示了新表和关系是如何融入现有数据库中的。

新的 `customers` 表和 `orders` 表之间存在一对多关系，其中客户处于“一”的一端。而 `products` 和 `orders` 表之间存在多对多关系，`orders_items` 表作为联接表（join table）。但是这种关系中的联接表除了两个外键之外，还有其他附加列。

这种关系中的联接表实际上代表了订单中的每一个订单项（line item），并包含对订单和产品的引用。但这还不够，该关系还需要定义销售的数量（quantity）和单价（unit price）。

联接表中包含附加数据会让事情变得复杂。之前产品和国家之间简单的多对多关系的联接表并没有任何额外的列，这允许 SQLAlchemy 获得完全的控制权，根据需要在这个表中插入或删除条目。但当存在附加列时，如果需要插入新项目，SQLAlchemy 怎么知道应该在那些额外的列中写入什么内容呢？

带有附加列的多对多关系的联接表，在使用 SQLAlchemy 时需要采用一种自动化程度较低的工作流，因为当链接两个实体时，应用程序必须为属于该关系一部分的附加列提供值。

作为为 RetroFun 实现订单的第一步，应用程序可以扩展加入 `Customer`（客户）和 `Order`（订单）模型，并在它们之间建立一对多关系。这些内容被添加到了 `models.py` 的底部。

**代码清单 22 `models.py`：订单与客户**

```python
from datetime import datetime
from uuid import UUID, uuid4
from sqlalchemy.orm import WriteOnlyMapped

# ...

class Order(Model):
    __tablename__ = 'orders'

    id: Mapped[UUID] = mapped_column(default=uuid4, primary_key=True)
    timestamp: Mapped[datetime] = mapped_column(default=datetime.utcnow,
                                                index=True)
    customer_id: Mapped[UUID] = mapped_column(ForeignKey('customers.id'),
                                              index=True)

    customer: Mapped['Customer'] = relationship(back_populates='orders')

    def __repr__(self):
        return f'Order({self.id.hex})'

class Customer(Model):
    __tablename__ = 'customers'

    id: Mapped[UUID] = mapped_column(default=uuid4, primary_key=True)
    name: Mapped[str] = mapped_column(String(64), index=True, unique=True)
    address: Mapped[Optional[str]] = mapped_column(String(128))
    phone: Mapped[Optional[str]] = mapped_column(String(32))

    orders: WriteOnlyMapped['Order'] = relationship(back_populates='customer')

    def __repr__(self):
        return f'Customer({self.id.hex}, "{self.name}")'
```

这些模型中有几个新概念。接下来的小节将逐一介绍它们。

### UUID 主键 (UUID Primary Keys)

这两个新模型最重要的一点不同是，它们的 `id` 列是使用 `UUID` 类型定义的，而不是之前所有模型中使用的 `int` 键。

**注意**

对 `UUID` 类型的支持是在 SQLAlchemy 2.0 中引入的。官方文档中包含了一个自定义 UUID 类型的实现示例，可用于较旧的版本。

之前使用的自增整数主键存在一个问题：当它们被包含在 URL 或电子邮件中时，会间接允许人们估算出它们所引用的数据库表的大小。大多数企业可能会倾向于对他们的客户数或订单数保密，因此为这些表使用整数键并不是一个好主意。

避免泄露此类信息的一种方法是放弃使用数字主键。新模型将 `id` 定义为 `UUID`，这是一个 16 字节的二进制序列。UUID 有几种类型，其中一种名为 UUID4 的特定类型是作为主键的绝佳选择。如果你不熟悉 Python 中对 UUID4 的支持，以下 Python 会话展示了如何生成并打印它们：

```python
>>> from uuid import uuid4
>>> id = uuid4()
>>> id.bytes
b'kF\xf8\xe9o\x94MM\xad\xfe\x15\xe1\xeb\xb1\xd0\xac'
>>> id.hex
'6b46f8e96f944d4dadfe15e1ebb1d0ac'
```

不幸的是，SQLAlchemy 只能自动管理整数主键。为了避免每次添加新的 `Order` 或 `Customer` 实例时都必须记住创建并分配一个 UUID4，这两个模型中的 `id` 列都被赋予了一个 `default`（默认）参数，如果应用程序没有赋值，它会自动为它们分配值。

`default` 参数可以设置为一个常量值或一个可调用对象（callable，如函数）。如果将其设置为可调用对象，SQLAlchemy 每次需要为该列提供默认值时都会调用它。上面的 `id` 列将 `uuid4` 函数作为默认值传递，这样每个新项目都会获得其自己新生成的 UUID4。在将函数作为默认列值传递时，重要的是要记住不要在函数名称后面加上 `()`。SQLAlchemy 需要的是对该函数本身的引用，以便在需要生成值时可以调用它。

如上面的 Python 示例所示，两个类中的 `__repr__()` 方法都使用了 UUID 对象的 `hex` 属性，将二进制的 UUID4 解码为可打印的十六进制字符串以供调试之用。

客户与订单之间的一对多关系是通过在“多”的一端（即 `Order` 模型）添加一个外键建立的。这就是 `customer_id` 列，该列也被赋予了 `UUID` 类型，以匹配 `Customer.id` 的类型。

### 日期和时间列 (Date and Time Columns)

`Order` 模型具有一个使用 `datetime` 类型声明的 `timestamp`（时间戳）列。与 `UUID` 类型一样，SQLAlchemy 会自动将 Python 的 `datetime` 对象映射到数据库中适当的类型。

`timestamp` 列也有一个 `default` 参数。将 `datetime.utcnow` 作为默认值传递，将使得 SQLAlchemy 在每次向数据库添加新订单时调用 `datetime.utcnow()`。这实际上意味着在添加订单时可以让 `timestamp` 列保持未分配状态，然后在提交操作期间会自动设置当前的日期和时间。再次注意，`default` 参数中未包含 `()`，因此 SQLAlchemy 收到的是对该函数的引用，而没有调用它。

当在数据库中处理日期和时间值时，保持统一的时区非常重要。最明智的做法是将所有时间戳存储在 UTC 时区，正是出于这个原因，默认值设置为了 `utcnow` 而不是 `now`。当向用户展示时，应用程序可以将从数据库检索的 UTC 时间戳转换为客户端的时区。对于 Web 应用程序，这通常在可以访问用户时区的 Web 浏览器中完成。

### 只写关系 (Write-Only Relationships)

这些模型上的关系属性与制造商和产品之间的关系配置类似。`Order.customer` 关系使用了默认的惰性求值（lazy evaluation），但 `Customer.orders` 关系有一个全新的定义：

```python
    orders: WriteOnlyMapped['Order'] = relationship(back_populates='customer')
```

这里使用了 `WriteOnlyMapped` 类型提示来定义一个配置了 `lazy='write_only'` 选项的关系。当不使用或不希望使用类型提示时，可以在 `relationship()` 调用中提供 `lazy` 参数。

为什么这种关系有所不同？一般来说，关系的惰性求值只在某些情况下有意义。那些加载“一”端（如 `Order.customer`）可能只是被偶尔使用的关系，非常适合进行惰性求值；还有那些预期元素数量较少的关系（如上一章中 `Product.countries` 关系）也同样适合。

`Customer.orders` 被定义为 `write_only`（只写）关系的原因是，对其进行惰性求值并不是非常有用。对于回头客来说，这可能是一个包含很多条目的关系，而将客户的所有订单集合作为一个列表获取极有可能派不上用场。对于这种关系，有效的方法是能够仅请求客户的部分订单，例如最近的一个，或者上个月下的订单。但是，惰性加载的关系没有提供一种可以配置检索元素范围的过滤器的方法。

`write_only` 加载器之所以方便，是因为它不试图加载关系，而是生成一个查询对象（query object），你可以自己执行这个查询对象，甚至可以在添加了过滤器、排序或你可能需要的任何其他选项之后再执行。该关系对象还具有 `add()`、`add_all()` 和 `remove()` 方法，可用于在关系中添加或删除元素。

`write_only` 关系在实践中是如何工作的？你将在本章后面看到这种关系的实际应用。

### 关联对象模式 (Association Object Pattern)

下一步是在 `Order` 和 `Product` 模型之间创建多对多关系，这将定义每个订单的内容。对于简单的、联接表中没有额外列的多对多关系，联接表可以被创建为 `Table` 实例并交给 SQLAlchemy 管理。因为现在的这种关系需要额外的数据，联接表被创建为 `Model` 的子类，以允许应用程序管理附加的列。SQLAlchemy 将这种定义多对多关系的替代方法称为**关联对象模式**（Association Object Pattern）。

下面你可以看到新的联接表，它被添加到 `models.py` 的底部。

**代码清单 23 `models.py`：订单项目 (Order item) 模型**

```python
class OrderItem(Model):
    __tablename__ = 'orders_items'

    product_id: Mapped[int] = mapped_column(ForeignKey('products.id'),
                                            primary_key=True)
    order_id: Mapped[UUID] = mapped_column(ForeignKey('orders.id'),
                                           primary_key=True)
    unit_price: Mapped[float]
    quantity: Mapped[int]
```

`OrderItem` 模型的主键由两个外键列组成，这与在上一章中更简单的多对多关系的做法类似。通过不添加 `Optional` 类型提示，这两个键都是必需的（在数据库术语中称为 non-nullable，不可为空），这意味着如果产品或订单被删除，此表中引用该被删除项目的所有条目都必须被移除。

该模型类有两个额外的列，用于存储所订购产品的单价（unit price）和数量（quantity），这是获取与购买相关的所有信息所必需的。

现在到了有趣的部分。产品和国家之间较简单的多对多关系在两个模型上都使用了 `relationship` 的 `secondary` 参数，这对于 SQLAlchemy 知道如何操作就足够了。不幸的是，在这里无法使用 `secondary`，因为应用程序由于存在额外的列而不能放弃对联接表的控制权。

让这种方案发挥作用的解决方法源于这样一个事实：一个多对多关系可以被认为是两个一对多关系；或者更准确地说，是第一个模型与联接表之间的一对多关系，以及联接表与第二个模型之间的多对一关系。事实证明，如果你分别考虑这种关系的两半，那么就不需要依赖 `secondary` 参数了。

下面你可以看到如何使用一对多关系对象来实现多对多关系的两端。

**代码清单 24 `models.py`：拆解后的多对多关系**

```python
class Product(Model):
    # ...
    order_items: WriteOnlyMapped['OrderItem'] = relationship(
        back_populates='product')
    # ...

class Order(Model):
    # ...
    order_items: Mapped[list['OrderItem']] = relationship(
        back_populates='order')
    # ...

class OrderItem(Model):
    # ...
    product: Mapped['Product'] = relationship(back_populates='order_items')
    order: Mapped['Order'] = relationship(back_populates='order_items')
    # ...
```

其结果是添加了四个关系属性，为多对多关系的每个“一对多”半部分各添加两个。一个 `Order` 实例可以使用其 `order_items` 关系属性来获取包含在订单中的订单项目列表。该关系返回的列表中的每个元素都将是 `OrderItem` 联接表模型的实例，它提供了对产品、单价和数量的访问。

从产品端查看关系，产品的 `order_items` 关系属性代表了购买记录列表，它们同样是 `OrderItem` 的实例，每个实例都提供了对订单（进而链接到客户）、单价和数量的引用。因为一个产品很可能已被多次售出，该关系的这部分使用了 `write_only` 加载器来定义，这将允许应用程序使用过滤器、排序选项和分页来查询此列表。

### 新的数据库迁移 (A New Database Migration)

现在 `models.py` 中实现客户和订单的更改已完成，是时候迁移数据库了，以便将这些更改应用进去。使用以下命令创建第二次数据库迁移：

```text
(venv) $ alembic revision --autogenerate -m "customers and orders"
```

在确认生成的迁移脚本包含这三个新表之后，将其应用到数据库中：

```text
(venv) $ alembic upgrade head
```

此时数据库应该已准备好接受客户和订单数据了。

### 如何创建订单 (How to Create an Order)

带有附加列的多对多关系功能极其强大，但其缺点是比起简单的多对多关系，它们需要更多的工作，因为联接表必须由应用程序进行管理。

使用这种解决方案该如何创建订单呢？以下是具体步骤：

* 首先，创建一个 `Customer` 实例；如果是回头客，则加载现有的实例。
* 接下来，创建一个 `Order` 实例并将其与该客户关联起来，可以通过在构造函数中传递 `customer` 参数来实现，也可以通过对 `Customer.orders` 关系调用 `add()` 方法来实现。
* 对于订单中的每个订单项，创建一个带有产品、单价和数量的 `OrderItem` 实例，并将其追加（append）到该订单的 `order_items` 关系中。

如果你更喜欢在实际代码中查看这一过程，以下会话将写入一个包含两个项目的订单：

```python
>>> # 导入所有必要的内容并创建一个会话
>>> from models import Product, Customer, Order, OrderItem
>>> from db import Session
>>> session = Session()

>>> # 创建一个新客户
>>> c = Customer(name='Jane Smith')

>>> # 创建一个新订单，将其添加到客户和数据库会话中
>>> o = Order()
>>> c.orders.add(o)
>>> session.add(o)

>>> # 在订单中添加第一个订单项：产品 #45，价格 $45.50
>>> p1 = session.get(Product, 45)
>>> o.order_items.append(OrderItem(product=p1, unit_price=45.5, quantity=1))

>>> # 添加第二个订单项：2 个产品 #82，单价 $37
>>> p2 = session.get(Product, 82)
>>> o.order_items.append(OrderItem(product=p2, unit_price=37, quantity=2))

>>> # 将订单（连同客户和订单项一起）写入数据库
>>> session.commit()

>>> # 检查分配给新订单的 UUID 和时间戳默认值
>>> o.id
UUID('a73c6aad-8ba9-4550-ac2f-1fcc9285cddc')
>>> o.timestamp
datetime.datetime(2023, 2, 24, 19, 52, 47, 293727)
```

值得注意的是，用于向关系中添加或从关系中移除项目的方法并不总是相同的。对于表现得像标准 Python 列表的关系，使用 `append()` 和 `remove()` 方法。你可以看到在上面的示例中，`Order.order_items` 关系是如何使用 `append()` 的。

使用 `write_only` 加载器的关系不遵循列表语义，因为相关的项目永远不会被直接加载。这些关系属于 `WriteOnlyCollection` 类型，并拥有 `add()` 和 `delete()` 方法。上面的示例在 `Customer.orders` 关系上使用了 `add()`。

### 删除 (Deletions)

与之前的关系一样，了解在实体被删除时会发生什么非常重要。如果某个被至少一条 `OrderItem` 条目引用的 `Product` 或 `Order` 实体被删除，SQLAlchemy 将尝试在失效的 `OrderItem` 实例外键中写入 `NULL`。此模型中的两个外键都是故意定义为必填的（不可为空），因此该尝试将会失败。在处理产品和国家的简单多对多关系时这并不是一个问题，因为该关系的 `secondary` 选项确保了当链接的实体之一被删除时，联接表中的元素也会被随之删除。

有两种选项可以处理不使用 `secondary` 选项的多对多关系中的这个问题。一种可能的解决方案是实现一种与在 `Manufacturer.products` 关系中配置的类似的“删除”（delete）级联，它会自动删除孤立的 `OrderItem` 条目，这与 SQLAlchemy 在 secondary 类型的关系上执行的操作类似。另一种选项是假设当存在引用产品或订单的 `OrderItem` 实例时，这些产品或订单不能被删除。

第二个选项实际上是一个“无作为”（do nothing）选项，因为当产品或订单被删除时，SQLAlchemy 会返回一个错误。使联接表中的外键成为必填项是一种便利的方法，可以确保产品或订单只有在没有 `OrderItem` 实例指向它们时才能被删除。为了能够删除订单，应用程序首先需要删除所有与该订单关联的 `OrderItem` 实体，然后才能移除 `Order` 实体。对于这种关系，将采用这种方法。

`OrderItem` 实例可以被删除吗？因为数据库中没有其他实体的外键指向它们，所以这些实体可以安全地被删除，且不存在任何破坏数据库完整性的风险。可以通过从关系的任一侧移除相应的实例，或者在 `Order` 或 `Product` 模型的对应 `order_items` 关系中调用相关方法来删除 `OrderItem` 实体。下面是一个示例：

```python
>>> # 这假设 "oi" 包含了要删除的 OrderItem 实例，
>>> # 从 Order 实例 "o" 中删除该 OrderItem
>>> o.order_items.remove(oi)
>>> session.commit()

>>> # 从 Product 实例 "p" 中删除该 OrderItem
>>> p.order_items.delete(oi)
>>> session.commit()
```

### 订单导入器脚本 (An Order Importer Script)

为了能够使用充满订单的数据库来运行查询和进行实验，下面的脚本从 CSV 文件中导入了大量随机生成的订单。将以下代码复制到项目目录中名为 `import_orders.py` 的文件中。

**代码清单 25 `import_orders.py`：从 CSV 文件导入客户和订单**

```python
import csv
from datetime import datetime
from sqlalchemy import select, delete
from db import Session
from models import Product, Customer, Order, OrderItem

def main():
    with Session() as session:
        with session.begin():
            session.execute(delete(OrderItem))
            session.execute(delete(Order))
            session.execute(delete(Customer))

    with Session() as session:
        with session.begin():
            with open('orders.csv') as f:
                reader = csv.DictReader(f)
                all_customers = {}
                all_products = {}

                for row in reader:
                    if row['name'] not in all_customers:
                        c = Customer(name=row['name'], address=row['address'],
                                     phone=row['phone'])
                        all_customers[row['name']] = c
                    
                    o = Order(
                        timestamp=datetime.strptime(row['timestamp'],
                                                    '%Y-%m-%d %H:%M:%S'))
                    all_customers[row['name']].orders.add(o)
                    session.add(o)

                    product = all_products.get(row['product1'])
                    if product is None:
                        product = session.scalar(select(Product).where(
                            Product.name == row['product1']))
                        all_products[row['product1']] = product
                    o.order_items.append(OrderItem(
                        product=product,
                        unit_price=float(row['unit_price1']),
                        quantity=int(row['quantity1'])))

                    if row['product2']:
                        product = all_products.get(row['product2'])
                        if product is None:
                            product = session.scalar(select(Product).where(
                                Product.name == row['product2']))
                            all_products[row['product2']] = product
                        o.order_items.append(OrderItem(
                            product=product,
                            unit_price=float(row['unit_price2']),
                            quantity=int(row['quantity2'])))

                    if row['product3']:
                        product = all_products.get(row['product3'])
                        if product is None:
                            product = session.scalar(select(Product).where(
                                Product.name == row['product3']))
                            all_products[row['product3']] = product
                        o.order_items.append(OrderItem(
                            product=product,
                            unit_price=float(row['unit_price3']),
                            quantity=int(row['quantity3'])))

if __name__ == '__main__':
    main()
```

此脚本中使用的许多技术与产品导入器脚本中使用的类似。`main()` 函数中的第一个会话块删除了所有订单和客户，以便从干净的表开始。然后，在第二个会话块中，逐行读取和处理 CSV 文件。

数据文件中的每一行包含了有关一个订单的信息，具有以下字段：

* `name`：客户的姓名。
* `address`：客户的地址。
* `phone`：客户的电话号码。
* `timestamp`：订单的日期和时间。
* `product1`, `unit_price1` 和 `quantity1`：该订单中的第一个订单项。
* `product2`, `unit_price2` 和 `quantity2`：该订单中的第二个订单项；或者 `quantity2` 的值为 "0" 以表明此订单没有第二个订单项。
* `product3`, `unit_price3` 和 `quantity3`：该订单中的第三个订单项；或者 `quantity3` 的值为 "0" 以表明此订单没有第三个订单项。

`all_customers` 字典跟踪了从文件中读取订单时创建的 `Customer` 实例，而 `all_products` 字典则维护了一个从数据库加载的产品的缓存，以减少发出的查询数量。

创建一个 `Order` 实例并将其链接到客户。`timestamp` 属性明确设置为从 CSV 文件中导入的日期和时间，以防止此模型中的 `default` 子句将所有订单的时间戳设置为运行该脚本时的时间。

为了完成该订单，脚本创建了一、两或三个 `OrderItem` 实例并将其追加到该订单中。对于每个订单项，如果是首次出现的产品则通过查询从数据库中加载，如果是已经遇到过的产品则从 `all_products` 缓存中获取。

在运行此脚本之前，必须将 `orders.csv` 文件的副本放在项目目录中。你可以从本书的 GitHub 仓库下载该文件。

运行以下命令执行该脚本并导入所有订单：

```text
(venv) $ python import_orders.py
```

这个脚本应该只需几秒钟即可导入订单数据。

### 查询 (Queries)

有了一个包含大量客户和订单数据的数据库，现在就可以创建各种有趣的查询了。首先，在全新的 Python shell 中导入所有所需的类和函数，并创建一个数据库会话：

```python
>>> from sqlalchemy import select, func
>>> from db import Session
>>> from models import Product, Customer, Order, OrderItem
>>> session = Session()
```

我们来测试一下新的 `write_only` 关系。下一个查询按名字获取一个客户，然后访问其 `orders` 关系属性：

```python
>>> c = session.scalar(
        select(Customer)
        .where(Customer.name == 'John Butler'))
>>> c
Customer(14a4d407bca54a69a0118715b664032a, "John Butler")
>>> c.orders
<sqlalchemy.orm.writeonly.WriteOnlyCollection object at 0x10ae1be20>
```

如你所见，这种类型的关系并不以列表的形式呈现自己。但这个 `WriteOnlyCollection` 对象拥有一个 `select()` 方法，该方法返回一个查询，当执行该查询时即可检索相关的对象：

```python
>>> session.scalars(c.orders.select()).all()[Order(2971e3d105aa4394822c227da3f4a743), ..., Order(6e5214f6af744d02bea74a6228dec725)]
```

你可以手工构建相同的查询，但拥有 `write_only` 关系就可以让 SQLAlchemy 自动生成该查询。而且由于这是一个查询，所以可以通过添加额外的子句对其进行扩展，这不同于你以前看到的列表类型的关系。以下是一些这样的例子：

```python
>>> # 将订单从最新到最旧排序
>>> session.scalars(
        c.orders.select()
        .order_by(Order.timestamp.desc())
    ).all()[Order(4cbd2174ee6a4f52bc89a65ff74942d2), ..., Order(6e5214f6af744d02bea74a6228dec725)]

>>> # 最多获取一个订单
>>> session.scalar(
        c.orders.select()
        .limit(1))
Order(2971e3d105aa4394822c227da3f4a743)
```

请注意，在你的系统上打印这些订单查询结果时会显示不同的主键值，因为 UUID 是在导入订单时随机生成的。

系统中有多少客户和订单？接下来的查询获取了这些计数：

```python
>>> session.scalar(select(func.count(Customer.id)))
2754
>>> session.scalar(select(func.count(Order.id)))
4728
```

每个 `OrderItem` 实例包含订单的某个特定订单项中产品的单价和数量，但它们并不包括该项的总价，这需要进行计算。下一个查询列出了总价最高的前三个订单项，以及被订购的产品。

```python
>>> item_total = (OrderItem.unit_price * OrderItem.quantity).label(None)
>>> q = (select(item_total, Product)
         .join(Product.order_items)
         .order_by(item_total.desc())
         .limit(3))
>>> session.execute(q).all()[(385.95000000000005, Product(127, "ZX Spectrum")), (283.16, Product(127, "ZX Spectrum")),
(259.98, Product(127, "ZX Spectrum"))]
```

为了完成这个查询，价格计算需要用产品的单价乘以订购的数量。这通过 `item_total` 变量表示，它存储了这个计算的一个加了标签的版本。

请注意，上述查询返回的金额可能会因为你使用的数据库以及数据库版本的不同而存在极小的差异。这是由于浮点数运算不精确的性质所导致的。

这个查询的要求是列出订单项的总价以及相关产品，因此这是传给 `select()` 的两个参数。由于这两个参数来自数据库中不同的表，所以需要进行联接（join）。传给 `join()` 的 `Product.order_items` 参数告诉 SQLAlchemy，该查询将位于左侧的实体 `Product` 和右侧的实体 `OrderItem` 联接起来。使用反向关系 `Order.order_items` 是等效的，那时联接中各表的位置将被交换，但返回的结果将会是一样的。

该查询最有趣的部分是，SQLAlchemy 理解存储在 `item_total` 中的两个列相乘的运算意图是在查询语句内部执行，而不是在 Python 进程中执行。这可能会引起一些混淆，因为这是 SQLAlchemy 的一种带有“魔法”色彩的行为。模型类的列属性具有其自己关于数学运算符的定制实现，它们并不是真地去执行任何计算，而是将运算转换为相应的 SQL 查询，以便由数据库来执行这些计算。

如果你好奇这个查询生成的 SQL 究竟是什么，可以将其打印出来看看：

```python
>>> print(q)
SELECT orders_items.unit_price * orders_items.quantity AS anon_1,
products.id, products.name, products.manufacturer_id, products.year, products.cpu
FROM products JOIN orders_items ON products.id = orders_items.product_id
ORDER BY anon_1 DESC LIMIT :param_1
```

由于要应对一些新的挑战，这是一个有趣的查询，但在现实中，观察单个订单项的作用并不大，因为它们只是订单的一部分，而订单可能包含许多一起购买的订单项。一个更加有用的查询应该考量订单的总销售额，即所有订单项的总和。下一个查询将找出考虑到所有项目总额的三个最昂贵的订单。这看起来可能更难实现，但查询语句与上面的示例惊人地相似：

```python
>>> order_total = func.sum(OrderItem.unit_price * OrderItem.quantity).label(None)
>>> q = (select(Order, order_total)
         .join(Order.order_items)
         .group_by(Order)
         .order_by(order_total.desc())
         .limit(3))
>>> session.execute(q).all()[(Order(a3e5d5187a7d420a8086dec947721a1c), 463.99),
(Order(4b659023464b43688f4eb49cc19cc787), 461.51),
(Order(8731df42c5fb45e7a90232d67dab3f9a), 443.3)]
```

让这个查询奏效的窍门是使用分组，连同 `sum()` 聚合函数。该查询检索了与订单项进行了联接的订单，且结果按订单进行分组，因此，属于同一个订单的所有订单项被折叠成单一结果以便可以进行聚合计算。

前一个查询中使用的 `item_total` 计算在此处被替换成了 `order_total`，它对每个订单项应用了同样的乘法计算，但由于该查询中的项被分组了，因此可以通过 `sum()` 函数将它们加在一起，以获得该订单的总金额。

请注意，根据你所使用的数据库以及数据库驱动程序的不同差异，`func.sum()` 聚合函数的结果可能作为 `Decimal`（十进制）对象返回，它能比标准的浮点运算更精确地表示数字。

下一个查询查找销量最高的前五款产品：

```python
>>> units = func.sum(OrderItem.quantity).label(None)
>>> q = (select(Product, units)
         .join(Product.order_items)
         .group_by(Product)
         .order_by(units.desc())
         .limit(5))
>>> session.execute(q).all()[(Product(41, "Commodore 64"), 2023), (Product(48, "Amiga"), 1578),
(Product(127, "ZX Spectrum"), 1004), (Product(16, "Apple II"), 600),
(Product(2, "BBC Micro"), 209)]
```

对于这个查询，针对所有分组后的订单项的销售数量总和创建了一个带标签的表达式。该查询检索并联接了产品与订单项，且按产品进行了分组。

在这里，你同样可能会看到汇总的结果是作为 Python 中 `Decimal` 类的实例返回的。

上面的查询中缺少的一个环节就是日期范围。通常情况下，企业会希望计算特定期间（如某个月或某季度）的销售统计数据。返回最高订单金额的查询，可以通过在 `where()` 子句中添加 `between()` 条件，约束其仅在某个日期范围内操作。以下是计算 2022 年 11 月份前 3 大订单的方法：

```python
>>> from datetime import datetime
>>> order_total = func.sum(OrderItem.unit_price * OrderItem.quantity).label(None)
>>> q = (select(Order, order_total)
         .join(Order.order_items)
         .where(Order.timestamp.between(
             datetime(2022, 11, 1), datetime(2022, 12, 1)))
         .group_by(Order)
         .order_by(order_total.desc())
         .limit(3))
>>> session.execute(q).all()[(Order(2cfeb68e0bed4fe7b0f3bbe707f194ee), 335.09000000000003),
(Order(5b02a2f26aa8499a96da008d3cff99f0), 318.48),
(Order(d53530d88c9f4f45b960bdddf1b89a40), 305.57)]
```

对于计算畅销产品前五名的查询，增加一个日期范围会产生点小麻烦，因为该查询并没有使用包含订单时间戳的 `Order` 模型。为了能够按日期过滤，该查询需要额外加入 `OrderItem` 与 `Order` 的联接，这实际上意味着要完全利用产品和订单之间的整个多对多关系。

```python
>>> units = func.sum(OrderItem.quantity).label(None)
>>> q = (select(Product, units)
         .join(Product.order_items)
         .join(OrderItem.order)
         .where(Order.timestamp.between(
             datetime(2022, 11, 1), datetime(2022, 12, 1)))
         .group_by(Product)
         .order_by(units.desc())
         .limit(5))
>>> session.execute(q).all()[(Product(41, "Commodore 64"), 157), (Product(48, "Amiga"), 139),
(Product(127, "ZX Spectrum"), 65), (Product(16, "Apple II"), 46),
(Product(2, "BBC Micro"), 23)]
```

请注意，这种使用关联对象模式建立的多对多关系，它的两段联系都需要显式地指明联接，而这与之前在产品和国家之间的那个较为简单的关系不同，后者基于关系的 `secondary` 参数，SQLAlchemy 会借助单一的一个 `join()` 子句，自动对数据库发出这两个联接。这是你在手动管理多对多关系时所牺牲掉的另一个小便利。

前面很多查询都在订单时间戳上使用了 `between()` 过滤器，以便将结果约束在某个特定的时间段。处理时间戳时，另一种常见的查询模式是获取按某个时间单位（如日、月、季度或年）分组的结果。这要难实现一些，因为必须将时间戳转换为能被用于 `group_by()` 子句的某种形式，如此才能将每个时间间隔的所有结果聚合起来。

接下来的查询使用了 `extract()` 函数从订单时间戳中提取年份和月份，然后按它们进行分组，以此计算 2022 年内各个月的每月总销量。

```python
>>> month = func.extract('month', Order.timestamp).label(None)
>>> year = func.extract('year', Order.timestamp).label(None)
>>> units = func.sum(OrderItem.quantity).label(None)
>>> q = (select(year, month, units)
         .join(OrderItem)
         .where(Order.timestamp.between(
             datetime(2022, 1, 1), datetime(2023, 1, 1)))
         .group_by(year, month)
         .order_by(year, month))
>>> session.execute(q).all()[(2022, 1, 505), (2022, 2, 426), (2022, 3, 525), ..., (2022, 12, 564)]
```

`extract()` 函数接收一个例如天（day）、周（week）、月（month）、季度（quarter）或年（year）的单位作为第一个参数，接着是一个 datetime 类型的列，并返回所请求的日期或时间组成部分。上述示例将年份和月份提取出来作为单独的结果值，然后使用一个复合的 `group_by()` 子句同时按两者进行分组。结果接着按这相同的两个值以升序排列。

如前所述，对于某些数据库，经过计算或函数得到的结果将作为 `Decimal` 对象返回。上述示例中打印出来的结果来自 SQLite，它使用标准的 `int` 和 `float` 数值。如果使用 MySQL，你将获得相同的结果，但它们的和将会是 decimal 对象：

```python[(2022, 1, Decimal('505')), (2022, 2, Decimal('426')), ..., (2022, 12, Decimal('564'))]
```

当使用 PostgreSQL 运行同一个查询时，结果将以另一种格式返回：

```python[(Decimal('2022'), Decimal('1'), 505), (Decimal('2022'), Decimal('2'), 426), ...,
Decimal('12'), 564)]
```

在这里，`extract()` 函数调用的结果是十进制（decimal）对象，而汇总和则作为整数返回。这些都是各数据库引擎之间次要的实现差异。当你收到一个 `Decimal` 对象时，你可以使用 `int()` 函数将其转换为原始整数类型：

```python
>>> from decimal import Decimal
>>> int(Decimal('2022'))
2022
```

你也可以使用 `float()` 转换函数将十进制对象转换为浮点数，但请注意，转换过程中可能会丢失一些精度。

## 更多聚合技术 (More Aggregation Techniques)

你要添加到 RetroFun 数据库的下一个功能是支持客户编写的产品评论。一份客户评论包括 1 到 5 星之间的星级评分，以及可选的文字点评内容。

考虑到实现方面，一份客户评论会将一位客户与一个产品联系起来，因此这两个模型之间将出现一种新关系。为了决定哪种类型的关系合适，你必须考虑关系两端的基数（cardinality）。鉴于通常客户应该能够评论多款产品，而且一款产品可以被多位客户评论，那么符合此问题类型的关系再一次落在了多对多关系上。

下图展示了一个连接产品与客户的新的 `product_reviews` 联接表。

应该使用上一章中那种简单的多对多风格，还是像上面订单所用的那种更高级的风格？由于这种关系需要额外的存储空间用于星级评分和评论文本，因此基于关联对象模式的高级解决方案才是正确的选择。

以下是代表此关系的联接表的模型，此外还有在 `Product` 和 `Customer` 模型中新增的关系属性：

**代码清单 26 `models.py`：拆解后的多对多关系**

```python
from sqlalchemy import Text

class Product(Model):
    # ...
    reviews: WriteOnlyMapped['ProductReview'] = relationship(
        back_populates='product')
    # ...

class Customer(Model):
    # ...
    product_reviews: WriteOnlyMapped['ProductReview'] = relationship(
        back_populates='customer')
    # ...

class ProductReview(Model):
    __tablename__ = 'products_reviews'

    product_id: Mapped[int] = mapped_column(ForeignKey('products.id'),
                                            primary_key=True)
    customer_id: Mapped[UUID] = mapped_column(ForeignKey('customers.id'),
                                              primary_key=True)
    timestamp: Mapped[datetime] = mapped_column(default=datetime.utcnow,
                                                index=True)
    rating: Mapped[int]
    comment: Mapped[Optional[str]] = mapped_column(Text)

    product: Mapped['Product'] = relationship(back_populates='reviews')
    customer: Mapped['Customer'] = relationship(
        back_populates='product_reviews')
```

这种关系的构建方式与产品和订单之间的构建方式非常相似。联接表以 `Model` 的子类形式编写，并且包含了三个附加列：存储评论时间戳的一列（配置了一个自动分配当前时间的默认选项）、数值形式的评分，以及一段评论文本。时间戳和星级评分是必填项（或称不可为空项）。评论文本是可选的，它的类型指定为 `Text`，而不是 `String`，SQLAlchemy 将其用于可能较长且未指定最大长度的文本块。

考虑到产品评论列表可能相当长，`Product` 和 `Customer` 模型中的关系属性都配置了 `write_only` 加载器。而在联接表中的关系属性映射到了单个实体上，所以这些都设为了默认的惰性加载机制。

生成包含这些变更的数据库迁移脚本并将其应用到数据库的命令是：

```text
(venv) $ alembic revision --autogenerate -m "product reviews"
(venv) $ alembic upgrade head
```

与处理产品和订单一样，在数据库中拥有一些数据对测试查询是很有帮助的。为此，以下脚本从 CSV 文件导入了一批产品评论。

**代码清单 27 `import_reviews.py`：从 CSV 文件导入评论**

```python
import csv
from datetime import datetime
from sqlalchemy import select, delete
from db import Session
from models import Product, Customer, ProductReview

def main():
    with Session() as session:
        with session.begin():
            session.execute(delete(ProductReview))

    with Session() as session:
        with session.begin():
            with open('reviews.csv') as f:
                reader = csv.DictReader(f)

                for row in reader:
                    c = session.scalar(select(Customer).where(
                        Customer.name == row['customer']))
                    p = session.scalar(select(Product).where(
                        Product.name == row['product']))
                    r = ProductReview(
                        customer=c,
                        product=p,
                        timestamp=datetime.strptime(row['timestamp'],
                                                    '%Y-%m-%d %H:%M:%S'),
                        rating=int(row['rating']),
                        comment=row['comment'] or None)
                    session.add(r)

if __name__ == '__main__':
    main()
```

相比于先前的导入器，这个导入器更简单一些，因为数据仅仅是导入到单张表中，也就是由 `ProductReview` 模型表示的联接表。

对于这个脚本，客户和产品实例被直接分配给每个新创建的 `ProductReview` 对象，这和使用 `write_only` 关系的 `add()` 方法达成了同样的效果。

`reviews.csv` 文件必须在项目目录下才能运行上面的脚本。你可以从本书的 GitHub 仓库下载该文件。

运行下一条命令来导入所有的评论：

```text
(venv) $ python import_reviews.py  # 译注：原著此处命令为 import_orders.py，可能为笔误，应为 import_reviews.py
```

### 查询 (Queries)

现在是时候启动一个 Python shell 然后运行一些查询了。首先，导入所有的必要函数与类，并创建一个数据库会话：

```python
>>> from sqlalchemy import select, func
>>> from db import Session
>>> from models import Product, Customer, ProductReview
>>> session = Session()
```

第一条查询用于计算所有客户的星级评分的平均值：

```python
>>> q = select(func.avg(ProductReview.rating))
>>> session.scalar(q)
3.7731384829505914
```

这条查询利用了 `avg()` 聚合函数，该函数可计算所有输入结果的平均值。记住一点，取决于你使用的究竟是何种数据库，其运算返回的结果有可能会以 `Decimal` 对象的形式来代替一个普通的数字展现出来。

更为实用的应当是计算某一个产品的平均评分。下面的查询将获取 ZX Spectrum 这台家用电脑的评分：

```python
>>> p = session.scalar(
        select(Product)
        .where(Product.name == 'ZX Spectrum'))
>>> q = (select(func.avg(ProductReview.rating))
         .where(ProductReview.product == p))
>>> session.scalar(q)
4.0
```

留心看上述的查询，其内的 `where()` 子句使用的是 `ProductReview.product` 这个关系属性创建的筛选条件。SQLAlchemy 的 ORM 模块会自动把这种高级别的筛选条件转变为采用 `ProductReview.product_id` 外键作为判断基准从而被纳入进底层 SQL 查询中去的那种更为基础和等效的条件。

另外一个能够激起兴趣的可选项是：生成一份拥有全部各个产品的各自综合评价成绩的报告来。而如下的一行查询就是为了此番意图而被制造出来的：

```python
>>> product_rating = func.avg(ProductReview.rating).label(None)
>>> q = (select(Product, product_rating)
         .join(Product.reviews)
         .group_by(Product)
         .order_by(product_rating.desc(), Product.name))
>>> session.execute(q).all()[(Product(19, "Apple IIc Plus"), 5.0), ..., (Product(138, "Timex Sinclair 1000"), 1.0)]
```

此处的该语句配合着分组运用了 `avg()` 函数运算，于是当前的平均值得以应用到了分组的级别上而不是直接加诸于全部返回结果集之上头。既然已将 `Product` 模型去与 `ProductReview` 两方作了一番联接，借此两者都分别能够在所对应的这句 `select()` 内去受到点拨请求并且也能一同在所关联的那个 `order_by()` 里面现身，在这结果集最开始是先根据评价得分的高低以跌序排列，随后在此基础上方才对产品名称运用以字母排布的规则。

正如你可能回忆起来的，在 `ProductReview` 这个模型里，`comment`（点评内容）这一列被规定成了可选的。随后的这个脚本将会衍生出一条含有各不带有文字评价的产品的对应比例清单来：

```python
>>> no_comment_percent = (
        100 - 100 * func.count(ProductReview.comment) / func.count(ProductReview.rating)
    ).label(None)
>>> q = (select(Product.name, no_comment_percent)
         .join(ProductReview.product)
         .group_by(Product)
         .order_by(no_comment_percent.desc(), Product.name))
>>> session.execute(q).all()[('464 Plus', 100.0), ('Acorn Atom', 100.0), ..., ('ZX81', 0.0)]
```

利用一个相当聪慧的技巧，这拥有标记标签的表述语句算出了那空白缺省评述的百发百中率：利用 `count()` 施放在 `ProductReview.comment` 当中它将回报这对应这一列并未为 `NULL` 的行总数量（其实也就等于有评价字的行），而把相同函数用来对应那个 `ProductReview.rating` 这边呢则回馈每个对应的整个总评价评价量，理由是它的评分总是必需会给出相应的。以此方法求空白的缺省评述通过这样一来去完成 `100.0 * comments / total` (算是有文字在里边的比值)，其后复从 100 里再把它给剥除出去去获得到空白篇这块的数据值了。那些在进行相乘和加减除法的过程中全叫 SQLAlchemy 翻译化解为底层的命令以便交付由着那边的数据库亲自担纲运算。

查询选出了那些个相对应的该当的名称还有由其经过推演的最终之比例，把所有相关的排位依这相关那部分进行了妥善排列之后便把各款的数字分隔计算得出了个结果。其在最后的收场中顺从那个占比高低的下降的法则并且也附带上依称呼去完成了这整个结果的排序。

## 练习 (Exercises)

是时候自己动手练习一下了。编写生成以下结果的查询：

1. 订单总额高于 $300 的订单，按销售金额从高到低降序排列。
2. 包含一台或多台 ZX81 电脑的订单。
3. 包含 Amstrad 制造的产品的订单。
4. 在 2022 年 12 月 25 日下单、且包含两个或以上订单项的订单。
5. 客户以及他们的首次与最后一次下单的日期和时间。提示：`min()` 和 `max()` 函数对这个查询有帮助。
6. 销售额最高的前 5 家制造商，按销售金额降序排列。
7. 产品、产品的平均星级评分以及其评论数量，按评论数量降序排列。
8. 产品及其平均星级评分，但仅计入包含书面文字点评内容的评论。
9. Commodore 64 电脑在 2022 年各个月份中的平均星级评分。
10. 客户以及他们给某款产品给出的最低和最高星级评分，按客户姓名按字母顺序排列。
11. 制造商及其产品的平均星级评分，按评分从高到低排序。
12. 产品的所属国家及其对应产品的平均星级评分，按评分从高到低排序。

---

以下是您要求翻译的四个章节的中文内容。为了保持技术准确性，所有的代码块、变量名以及专有名词（如 SQLAlchemy 独有的参数）均保持原样或附带英文标注。

---

# 页面分析解决方案 (A Page Analytics Solution)

本章的目标是利用您已经学到的概念来构建一个网络流量分析解决方案。这既是对前面章节演示技术的巩固，也是一个更复杂、更贴近现实的数据库设计示例。

## 第1部分：博客文章与作者 (Part 1: Blog Articles and Authors)

像现实世界中的许多公司一样，RetroFun 也有一个博客，作者在上面发布旨在促进销售的文章。在本节中，您将扩展数据库以记录公司博客上发布的文章，目的是在之后追踪这些文章的网络流量。

下面的代码块添加了博客文章和作者的模型。

**清单 28 models.py：博客文章与作者**
*(代码保持原样，详见原文档)*

`BlogArticle` 模型维护了一个标题（title）、指向作者和产品的外键，以及发布日期。`BlogAuthor` 模型仅存储作者的姓名。这两个模型的主键都是标准的自增整数。

此更改引入了两个新的“一对多”关系。一个是作者到文章的关系，由 `BlogAuthor.articles` 和 `BlogArticle.author` 属性管理；另一个是产品到文章的关系，由 `Product.articles` 和 `BlogArticle.product` 管理。

`BlogArticle.product_id` 外键是本项目中第一个被定义为可选（optional）的外键，这意味着博客文章不强制要求关联到某个产品。其设计思路是，公司博客将提供各种各样的文章，有些专门针对某个产品（如产品评测），而有些则更为宽泛。`BlogArticle.product` 关系对象也被设置了 Optional 类型提示，因为当 `product_id` 未设置时，其值将为 `None`。

## 第2部分：博客会话与浏览记录 (Part 2: Blog Sessions and Views)

在实现的第二阶段，引入了博客用户和会话。博客的每一位访客都将被视为一个“博客用户”，无论他是已知客户还是匿名访客。

这里的假设是 RetroFun 网站将使用 Cookies 或类似的机制来追踪其访客。每次用户进入博客时，都会为该用户创建一个新会话，并且在该次访问期间用户浏览的所有博客文章都将被记录在该会话下。下面的代码块显示了 `BlogUser` 和 `BlogSession` 模型的定义。

**清单 29 models.py：博客用户与会话**
*(代码保持原样，详见原文档)*

用户和会话都使用 UUID 作为主键，因为在 Web 应用程序中，这些标识符可能会存储在对访客可见的 Cookie 中。如前所述，在公共暴露可能泄露底层数据库表大小的情况下，不建议使用自增的数字标识符。

这里还引入了两个“一对多”关系。一个是博客用户与博客会话之间的关系，另一个是客户与博客用户之间的关系。这两种关系背后的逻辑基于这样一个假设：RetroFun 网站能够在不同的访问中“记住”用户。用户追踪逻辑的可能实现如下：

*   当访客首次进入网站时，创建一个新的博客用户，并将其标识符存储在客户端浏览器的 Cookie 中。同时启动一个博客会话，并与该博客用户关联。
*   当访客进入网站并发现博客用户 Cookie 时，仅创建一个新会话，并将其与 Cookie 中找到的博客用户关联。
*   在访问博客的任何页面时，如果用户同时以客户身份登录了 RetroFun 网站，则存储该客户与博客用户之间的关联。

支持客户和博客用户之间关联的 `BlogUser.customer_id` 外键被定义为可选的，因为许多博客用户可能并不是客户。还有一种可能是，客户在未登录的情况下访问了博客，那么他们将不会被识别出来。此解决方案的重要之处在于，RetroFun 网站应尽量将博客用户与客户进行匹配，因为正如您稍后将看到的，这允许生成更有趣的报告。

你可能无法立刻明白为什么客户和博客用户之间的关系被定义为“一对多”，而不是“一对一”。原因是数据库中的一个人并不总是由单个博客用户代表。例如，当匿名访客在手机上打开网站，随后又在笔记本电脑上打开时，就会创建两个不同的博客用户。如果后来此用户进行了购买并成为客户，那么意图是将该客户最终关联到这两个博客用户，以便能够分析他们在手机和笔记本电脑上的行为。

接下来要做的就是在博客文章和会话之间建立关联，用于记录用户在会话中浏览了哪些文章，简而言之，这就是一个记录页面浏览量（Page Views）的表。RetroFun 网站将在每次博客用户访问文章时向此表插入一条记录。考虑到这个新表，很明显它是文章和会话之间“多对多”关系的连接表（join table），因为一篇文章可以在许多会话中被浏览，而一个会话也可以浏览多篇文章。

**清单 30 models.py：博客浏览记录**
*(代码保持原样，详见原文档)*

对于这种关系，存储页面浏览的日期和时间很有用，这意味着必须使用高级的关联对象模式（Association Object style）。

这种关系提出了一个以前所有的多对多关系中不存在的有趣问题。用户可能会在单个 Web 会话的上下文中多次查看给定文章（例如，通过在浏览器中刷新页面），这意味着应该允许存在两条或多条具有相同文章和会话外键的 `BlogView` 条目。

您可能还记得，多对多关系将两个外键设置为连接表的复合主键，这可以防止出现重复记录。防止重复在许多情况下是有用的，但对于这种特定关系，应允许重复，以便可以准确计算所有页面浏览量。为了允许重复而进行的调整是：使用标准的数字自增 `id` 作为主键，而不是由两个外键组成的复合主键。

（此处为帮助您跟踪当前的数据库结构，原书中附有图表，展示了到目前为止所有的表和关系。）

信不信由你，这就是拥有一个基本的页面分析解决方案的数据存储所需的全部内容。现在是时候迁移数据库，以便记录并应用所有这些更改了：
```bash
(venv) $ alembic revision --autogenerate -m "blog integration"
(venv) $ alembic upgrade head
```

## 导入脚本 (Importer Scripts)
与之前所有的表一样，添加一些数据以便进行查询实验是很有用的。这里有一个从 CSV 文件导入文章和作者的脚本 `import_articles.py`，以及导入页面浏览记录的 `import_views.py`。
*(具体代码及执行命令详见原文档，注意导入海量数据时，采用了每 100 行 `session.commit()` 一次的批量提交策略)*

## 页面分析查询 (Page Analytics Queries)
数据库中有了所有这些新信息，就可以进行许多非常有趣的查询。

要计算 2022 年 11 月的总页面浏览量：
```python
>>> q = (select(func.count(BlogView.id))
         .where(BlogView.timestamp.between(
             datetime(2022, 11, 1), datetime(2022, 12, 1))))
```

获取 2022 年 11 月浏览量从高到低的博客文章排名：
*(详见原文档代码)* 如果您把该查询报告的所有浏览量加起来，总数将恰好是 4034，这与上一个查询一致。

但如果按“产品”来聚合浏览量，总浏览量可能就不等于 4034 了，这是因为部分博客文章并没有关联产品（`product_id` 为 `None`）。默认的 **内连接 (Inner Join)** 会丢弃这些没有匹配产品的文章。要保留这些文章，我们需要使用 **外连接 (Outer Join)**。

*   **完全外连接 (Full outer join)**：包含左右两表中所有未匹配的实体。
*   **左外连接 (Left outer join)**：仅包含左表中未匹配的实体。
*   **右外连接 (Right outer join)**：仅包含右表中未匹配的实体。

在 SQLAlchemy 中，通过在 `.join()` 中添加 `full=True` 或 `isouter=True` 可以实现完全外连接或左外连接。由于有些数据库（如较旧的 SQLite 或 MySQL）不支持完全外连接，我们可以通过反转连接方向或使用 `UNION` 将两个查询结合起来模拟这一行为。

## 第3部分：多语言博客文章 (Part 3: Multi-Language Blog Articles)

RetroFun 打算向国际销售。为此，需要扩展数据库以跟踪每篇文章的语言，以及哪些文章是其他原创内容的翻译版。

首先添加一个 `Language` 模型，并在语言和博客文章之间建立一对多关系。

**自引用关系 (Self-referential relationship)**
跟踪原创内容与其翻译之间的关系似乎很棘手。一篇原创文章可以有许多译文，而每篇翻译文章只能有一个原创来源。这暗示着这是一个一对多关系，并且关系的两端都是 `BlogArticle` 实体。在 SQLAlchemy 中，自引用关系需要一些额外的配置（即通过 `remote_side` 参数来消除关联歧义）。

在此部分中，您还将学习使用 `aliased()` 函数。当我们在查询中需要对同一个表进行自连接（Join）时，必须给其中一边赋予一个新的别名，以避免 SQL 语法上的歧义。例如：
```python
>>> from sqlalchemy.orm import aliased
>>> TranslatedBlogArticle = aliased(BlogArticle)
```
以下是对《A Page Analytics Solution》（页面分析方案）章节下指定两小节的中文翻译：

## 语言查询 (Language Queries)

语言支持为可以生成的查询增加了一个新的维度。请打开一个新的 Python 会话，并导入实验所需的常用组件：

```python
>>> from datetime import datetime
>>> from sqlalchemy import select, func
>>> from models import Language, BlogArticle, BlogView
>>> from db import Session
>>> session = Session()
```

首先，这是一个返回每种语言的文章数量的简单查询：

```python
>>> q = (select(Language, func.count(BlogArticle.id))
.join(Language.blog_articles)
.group_by(Language)
.order_by(Language.name))
>>> session.execute(q).all()
[(Language(1, "English"), 108), (Language(3, "French"), 25), (Language(2, "German"), 21),
(Language(4, "Italian"), 13), (Language(6, "Portuguese"), 25), (Language(5, "Spanish"), 17)]
```

这些计数针对所有文章，无论其是原创还是翻译。接下来的两个查询分别生成原创文章和翻译文章的计数：

```python
>>> q = (select(Language, func.count(BlogArticle.id))
.join(Language.blog_articles)
.where(BlogArticle.translation_of == None)
.group_by(Language)
.order_by(Language.name))
>>> session.execute(q).all()
[(Language(1, "English"), 108), (Language(3, "French"), 11), (Language(2, "German"), 6),
(Language(4, "Italian"), 5), (Language(6, "Portuguese"), 7), (Language(5, "Spanish"), 6)]

>>> q = (select(Language, func.count(BlogArticle.id))
.join(Language.blog_articles)
.where(BlogArticle.translation_of != None)
.group_by(Language)
.order_by(Language.name))
>>> session.execute(q).all()
[(Language(3, "French"), 14), (Language(2, "German"), 15), (Language(4, "Italian"), 8),
(Language(6, "Portuguese"), 18), (Language(5, "Spanish"), 11)]
```

这些查询使用 `BlogArticle.translation_of` 关系来过滤翻译中的原创内容，反之亦然，因为原创文章的此属性始终设置为 `None`。

**注意**：在为 SQLAlchemy 编写与 `None` 比较的表达式时，必须使用 `==` 和 `!=` 运算符。许多 Python 开发人员更喜欢使用 `is None` 或 `is not None`，但 SQLAlchemy 无法将这些 Python 语法直接转换为 SQL 表达式。

下一个查询更为棘手。目标是生成一份原创文章报告，并显示每篇原创文章拥有的可用翻译数量。解决方案是查询所有原创文章和翻译文章的配对，然后按原创文章分组，并对翻译文章应用计数函数。

```python
>>> from sqlalchemy.orm import aliased
>>> TranslatedBlogArticle = aliased(BlogArticle)
>>> article_count = func.count(TranslatedBlogArticle.id).label(None)
>>> q = (select(BlogArticle, article_count)
.join(TranslatedBlogArticle.translation_of)
.group_by(BlogArticle)
.order_by(article_count.desc(), BlogArticle.title))
>>> session.execute(q).all()
[(BlogArticle(63, "Business seven ability cup church similar itself"), 3), ...,
(BlogArticle(1, "Within across act song"), 1)]
```

这个查询使用了你以前没见过的 `aliased`（别名）函数。为了能够将文章与其翻译配对，需要对“自引用”的 `translation_of` 关系进行连接（join）。但是，在关系的两端使用同一个表会带来复杂性，因为当两边具有相同的表名时，无法独立地引用左侧或右侧。

SQL 通过“别名”解决了这种歧义。给其中一方起一个新名字，就可以像处理两个不同的表实例一样处理同一个表。上面创建的 `TranslatedBlogArticle` 别名代表了该关系的左侧（即从翻译文章指向原创文章的多对一关系）。

因此，现在有了 `TranslatedBlogArticle` 和 `BlogArticle`，并在它们之间进行了连接。`join(TranslatedBlogArticle.translation_of)` 表达式创建了以别名表为左侧、原始表为右侧的连接。

为了能够计算翻译数量，`TranslatedBlogArticle` 实例使用 `count()` 函数进行聚合。计数表达式被赋予了一个标签（label），以便它可以像之前多次做过的那样在 `order_by()` 子句中重复使用。

这个数据库设计非常灵活，允许进行更复杂有趣的查询。假设公司想要一份类似之前生成的每篇文章页面浏览量的报告，但增加了一个复杂性：**只列出原创文章，且聚合的浏览量要包含其所有翻译版本的浏览量**。为了与之前的查询保持一致，这还将涵盖 2022 年 11 月的数据。

你还记得，之前返回每篇文章浏览量的查询连接了 `BlogArticle` 和 `BlogView` 模型，然后按 `BlogArticle` 分组，并使用 `count()` 聚合函数。为了将翻译版本的浏览量包含在原创文章下，必须在结果集的每一行中都有一个引用“原创文章”的列，然后使用该列进行分组。

`BlogArticle.translation_of` 关系持有对原创文章的引用，但对于原创文章本身，此关系为 `None`。此查询需要的是一个具备“条件判断”功能的列：**如果文章是原创，则引用自身；如果文章是翻译，则引用其父级（原创）文章。**

SQL 语言提供了一个可以解决此问题的条件表达式，即 `CASE` 结构，在 SQLAlchemy 中可以通过 `case()` 函数使用。下面是一个使用该函数的带标签列定义：

```python
>>> from sqlalchemy import case
>>> original_id = case(
(BlogArticle.translation_of == None, BlogArticle.id),
else_=BlogArticle.translation_of_id).label(None)
```

`case()` 函数接受一个或多个元组作为参数。每个元组的第一个元素是条件，第二个元素是值。`case` 表达式的结果取自第一个评估为 `True` 的元组。`else_` 参数提供了一个当所有条件都不成立时使用的默认值。

在上述定义中，`case()` 检查 `translation_of` 关系是否为 `None`（表示它是原创）。如果是，则分配文章的 `id`。如果为 `False`（表示是翻译），则使用 `translation_of_id` 属性的值（即父级文章的 `id`）。

**注意**：尽管我们尽可能倾向于使用 ORM 实体，但 `case()` 函数中使用的值不能直接设置为模型实体对象，因此我们改用主键标识符（ID）。

现在，这个 `original_id` 列可以代替之前使用的博客文章实体，用于 `group_by()` 子句。

```python
>>> page_views = func.count(BlogView.id).label(None)
>>> q = (select(original_id, page_views)
.join(BlogArticle.views)
.where(BlogView.timestamp.between(
datetime(2022, 11, 1), datetime(2022, 12, 1)))
.group_by(original_id)
.order_by(page_views.desc()))
>>> session.execute(q).all()
[(171, 136), (76, 107), (98, 99), ..., (112, 2), (31, 2), (201, 1)]
```

不幸的是，这并不是最理想的结果，对吧？该查询按 `original_id`（数字主键）进行分组。虽然为了使用 `case()` 函数必须使用原始数值，但现在最好能将这些数字转换回它们所代表的实体。

解决这个问题的一个妙招是将 `original_id` 列与 `BlogArticle` 的别名实例进行连接，从而将每个数字与其对应的 `BlogArticle` 实体关联起来：

```python
>>> OriginalBlogArticle = aliased(BlogArticle)
>>> q = (select(OriginalBlogArticle, page_views)
.join(BlogArticle.views)
.join(OriginalBlogArticle, original_id == OriginalBlogArticle.id)
.where(BlogView.timestamp.between(
datetime(2022, 11, 1), datetime(2022, 12, 1)))
.group_by(OriginalBlogArticle)
.order_by(page_views.desc()))
>>> session.execute(q).all()
[(BlogArticle(171, "Our activity public responsibility represent"), 136), ...,
(BlogArticle(201, "Exist they particular important note kitchen current"), 1)]
```

这里创建了 `BlogArticle` 模型的第二个实例作为别名，命名为 `OriginalBlogArticle`。然后添加了一个额外的 `join()` 子句，将 `original_id` 值与之连接。

这是我们第一次在 `join()` 的第一个参数中不使用“关系”（relationship）。当提供关系时，SQLAlchemy 可以自动确定连接参数。但由于 `original_id` 和别名模型之间没有定义关系，我们需要提供更多细节。这种 `join()` 的替代格式将连接的右侧实体作为第一个参数，将连接条件作为第二个参数。

这个查询还可以进一步扩展，返回每个结果聚合了多少篇文章。对于没有翻译的文章，将返回 1；对于有翻译的文章，你将看到有多少篇文章的浏览量被合并到了结果中。

为此，需要在查询中添加第三列。你已经知道 `count()` 是计算行数的，所以直接使用 `count(BlogArticle.id)` 会得到和浏览量相同的结果（因为它们计算的是相同的行）。通过加入 `distinct()` 方法，可以消除重复并返回正确的文章计数：

```python
>>> q = (select(
OriginalBlogArticle,
page_views,
func.count(BlogArticle.id.distinct())
)
.join(BlogArticle.views)
.join(OriginalBlogArticle, original_id == OriginalBlogArticle.id)
.where(BlogView.timestamp.between(
datetime(2022, 11, 1), datetime(2022, 12, 1)))
.group_by(OriginalBlogArticle)
.order_by(page_views.desc()))
>>> session.execute(q).all()
[(BlogArticle(171, "Our activity public responsibility represent"), 136, 4), ...,
(BlogArticle(201, "Exist they particular important note kitchen current"), 1, 1)]
```

## 练习 (Exercises)

你想通过更多查询进行练习吗？编写能够返回以下结果的查询：

1. 2020 年 3 月页面浏览量超过 40 次的博客文章。
2. 翻译数量最多的博客文章。如果出现平局，则返回按字母顺序排在最前面的文章。
3. 2022 年 3 月的页面浏览量，按语言分类。
4. 按文章分类的页面浏览量，仅考虑德语内容。
5. 2022 年 1 月至 12 月期间的每月页面浏览量。
6. 2022 年 2 月的每日页面浏览量。

---

# 异步 SQLAlchemy (Asynchronous SQLAlchemy)

从 1.4 版本开始，SQLAlchemy 在 Core 和 ORM 模块中都包含了对使用 `asyncio` 包进行异步编程的支持。这是一个令人兴奋的改进，它将 SQLAlchemy 的强大功能带入了现代应用程序，例如使用 FastAPI Web 框架编写的应用程序。

## 异步有何不同？ (How is Async Different?)

异步编程范式在应用程序的执行模型中引入了一些差异。使异步编程变得困难的一个方面被巧妙地描述为“函数着色 (function coloring)”，这是对 Python 及其他语言在混合使用同步和异步代码时受到限制的一种比喻。

简而言之，函数着色意味着异步应用程序应避免运行耗时的同步函数，因为它们会阻塞并阻止并发。因此，使用 SQLAlchemy 的 Web 应用程序需要在其所有层中都使用异步代码，从上到下可能包括：Web 服务器、Web 框架、路由逻辑、SQLAlchemy 会话、SQLAlchemy 引擎以及数据库驱动。

另一个重要区别与“隐式数据库活动”有关。SQLAlchemy ORM 是一个高级框架，有时会自行决定发出数据库查询。最好的例子是配置为默认“延迟加载 (lazy loader)”的关系属性。由于异步模型中函数着色的限制，所有异步数据库活动必须发生在异步函数 (async def) 内部，因此这种隐式的加载行为不能存在于异步应用程序中。

## 异步数据库驱动 (Asynchronous Database Drivers)

要能够在异步应用程序中使用 SQLAlchemy，您必须使用兼容的数据库驱动程序：
*   **SQLite:** 使用第三方包 `aiosqlite`。连接 URL 示例：`sqlite+aiosqlite:///retrofun.sqlite`
*   **MySQL:** 支持 `aiomysql` 和 `asyncmy`。
*   **PostgreSQL:** 目前唯一的异步选项是 `asyncpg`。

## 引擎、元数据与会话 (Engines, Metadata and Sessions)

SQLAlchemy 提供了一个异步扩展。以下是一个适用于异步应用程序的 `db.py` 版本：
```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
# ...
engine = create_async_engine(os.environ['DATABASE_URL'])
Session = async_sessionmaker(engine, expire_on_commit=False)
```
注意：这里使用了 `expire_on_commit=False` 来禁用默认的在提交后将模型标记为过期的行为。因为如果模型过期，下次访问其属性时会触发隐式的数据库查询，这在异步代码中是不允许的。

`MetaData` 实例没有异步版本。如果您需要使用 `create_all()` 或 `drop_all()`，必须通过 `run_sync()` 方法来执行它们：
```python
async with engine.begin() as connection:
    await connection.run_sync(Model.metadata.drop_all)
```

## 关系加载器 (Relationships Loaders)

对于大多数情况，模型定义不需要为了异步而更改。唯一需要仔细检查的是关系加载器的配置。必须将所有默认的 `lazy='select'` 更改为更具可预测性的行为。

在异步下，安全的选择是将延迟加载更改为 `lazy='raise'`（这会在尝试隐式加载时抛出错误），或者显式指定 `lazy='joined'`（用于一对一或多对一，使用 INNER JOIN 或 LEFT OUTER JOIN 预先加载）以及 `lazy='selectin'`（用于多对多或一对多，执行附加查询进行预先加载）。`write_only` 加载器保持不变，因为它完美兼容异步操作。

## 会话刷新后的隐式 I/O (Implicit I/O After a Session is Flushed)

当新对象被添加到会话并且具有未初始化的列表样式关系属性时，`flush()` 操作会将其标记为“未加载”。这会导致下次访问它们时触发延迟加载并报错。为了在异步应用程序中解决此问题，您可以选择：
1. 使用 `write_only` 加载器。
2. 禁用会话中的 `autoflush`。
3. **在会话刷新之前确保所有列表风格的关系都已初始化为一个空列表。** (本书采用了利用 SQLAlchemy 事件系统 `event.listens_for` 自动初始化空列表的方法)。

## 查询 (Queries)

查询 API 本身不需要异步版本，因为构建查询的过程不包含阻塞功能。但是，执行查询的方法必须被 `await`：
```python
c64 = await session.scalar(select(Product).where(Product.name == 'Commodore 64'))
```
对于返回多行结果的查询，标准 Python 的迭代器会试图一次获取一条结果。由于异步环境无法在标准迭代器中执行 I/O，SQLAlchemy 提供了 `session.stream()` 和 `session.stream_scalars()` 方法来返回支持异步迭代协议 (`async for`) 的结果对象。

---

# SQLAlchemy 与 Web 应用程序 (SQLAlchemy and the Web)

无论您是在构建传统的 Web 应用程序，还是与前端或智能手机应用配合的 Web API，SQLAlchemy 都是 Python Web 服务器的绝佳选择。本章将演示它与 **Flask** 和 **FastAPI** 这两个流行框架的示例集成。

### 一般集成方法 (General Integration Approach)

最简单的方法就是“不使用特定集成”。您可以直接把前面章节写好的 `db.py` 和 `models.py` 放到您的应用程序中，并在需要数据库功能的任何地方使用 `Session` 上下文管理器。这种方法完全独立于 Web 框架，不需要额外的扩展。

### SQLAlchemy 集成技巧 (SQLAlchemy Integration Techniques)

如果您希望更好地封装和简化数据库功能，可以通过以下技术来改进：

**Disambiguation of SQLAlchemy Imports (消除 SQLAlchemy 导入歧义)**
由于 SQLAlchemy 导出了大量的类和函数，为了避免长长的导入列表以及可能的命名冲突，推荐使用命名空间导入法：
```python
import sqlalchemy as sa
import sqlalchemy.orm as so

# 使用示例:
# id: so.Mapped[int] = so.mapped_column(primary_key=True)
```

**Model Serialization (模型序列化)**
Web 应用程序经常需要将模型以 JSON 格式发送给客户端。一个常见且简单的做法是给每个模型类添加一个 `to_dict()` 方法，将模型实例的内部表示转换为字典，字典可以很容易地被 Python 标准库转化为 JSON 字符串。

### Alchemical 扩展包 (The Alchemical Package)

本书作者开发维护了 **Alchemical** 包，它将 Engine、MetaData、Session 和 Declarative Base 封装在一个单独的实例中，并提供了对 Flask 的良好集成支持，简化了配置，并支持 Alembic 迁移以及异步模式。

### Web 应用示例 (An Example Web Application)

本书的 GitHub 仓库提供了一个完整的示例应用程序，包含 Flask 版本和 FastAPI 版本。该应用提供了一个带有服务器端分页、排序和搜索功能的订单展示表格。

*   **Table Front End:** 前端使用 `grid.js` 库。它向后端的 `/api/orders` 发送包含 `start`、`length`、`sort` 和 `search` 参数的 GET 请求。
*   **Database Queries:** 后端代码定义了两个主要函数：`total_orders()` 用于获取记录总数，`paginated_orders()` 用于根据查询参数动态构建并返回当前页的记录列表。
*   **Endpoints:** 
    *   **Flask 路由：** 使用 Blueprint 注册。通过 `request.args.get()` 获取参数。由于 Alchemical 的集成，不需要手动管理 `Session` 的生命周期，每个请求结束后会话会自动关闭。
    *   **FastAPI 路由：** 由于 FastAPI 是异步的，路由被定义为 `async def` 函数，并使用 `APIRouter`。它使用异步版本的 Alchemical (`alchemical.aio`)，并且需要在 `async with db.Session() as session:` 上下文管理器中使用 `await session.stream()` 异步获取结果并序列化为 JSON 返回。

---

以下是 **"Solutions to the Exercises" (练习参考答案)** 章节的内容，已将所有题目描述和注释翻译为简体中文，同时为您保留了 Markdown 的 `shell` 代码块格式：

---
# 练习答案 (Solutions to the Exercises)
## 第 2 章 (Chapter 2)

1. 按字母顺序排列的制造年份为 1983 年的前三个产品。

```shell
>>> q = (select(Product)
		 .where(Product.year == 1983)
		 .order_by(Product.name)
		 .limit(3))
>>> session.scalars(q).all()
[Product(17, "Apple IIe"), Product(85, "Aquarius"), Product(26, "Atari 1200XL")]
```

2. 使用“Z80” CPU 或其任何克隆版本的产品。假设所有基于此 CPU 的产品在 `cpu` 列中都包含单词“Z80”。

```shell
>>> q = (select(Product)
         .where(Product.cpu.like('%Z80%')))
>>> session.scalars(q).all()
[ ... 63 results ... ]
```

3. 使用 "Z80" 或 "6502" CPU 或其任何克隆版本，且在 1990 年之前制造的产品，按名称字母顺序排序。

```shell
>>> q = (select(Product)
         .where(
             or_(Product.cpu.like('%Z80%'), Product.cpu.like('%6502%')),
             Product.year < 1990)
         .order_by(Product.name))
>>> session.scalars(q).all()
[ ... 90 results ... ]
```

4. 在 20 世纪 80 年代制造过产品的制造商。

```shell
>>> q = (select(Product.manufacturer)
         .where(Product.year.between(1980, 1989))
         .distinct())
>>> session.scalars(q).all()
[ ... 65 results ... ]
```

5. 名称以字母“T”开头的制造商，按字母顺序排序。

```shell
>>> q = (select(Product.manufacturer)
         .where(Product.manufacturer.like('T%'))
         .order_by(Product.manufacturer)
         .distinct())
>>> session.scalars(q).all()
['Tangerine Computer Systems', 'Technosys', 'Tesla', 'Texas Instruments',
'Thomson', 'Timex Sinclair', 'Tomy', 'Tsinghua University']
```

6. 首次和最后一次在克罗地亚（Croatia）制造产品的年份，以及制造的产品数量。

```shell
>>> q = select(
        func.min(Product.year), func.max(Product.year),
        func.count(Product.id)
    ).where(Product.country == 'Croatia')
>>> session.execute(q).first()
(1981, 1984, 4)
```

7. 每年制造的产品数量。结果应该从产品数量最多的年份开始，到产品数量最少的年份结束。未制造任何产品的年份无需包括在内。

```shell
>>> product_count = func.count(Product.id).label(None)
>>> q = (select(Product.year, product_count)
         .group_by(Product.year)
         .order_by(product_count.desc()))
>>> session.execute(q).all()
[(1983, 24), (1984, 21), (1985, 21), (1982, 17), (1986, 11), (1980, 10),
(1979, 9), (1977, 7), (1987, 6), (1981, 6), (1990, 5), (1989, 4), (1988, 2),
(1978, 2), (1969, 1), (1995, 1), (1992, 1), (1991, 1)]
```

8. 位于美国的制造商数量（注意，对于这些产品，`country` 字段被设置为 `USA`）。

```shell
>>> q = (select(func.count(Product.manufacturer.distinct()))
         .where(Product.country == 'USA'))
>>> session.scalar(q)
17
```

---

## 第 3 章 (Chapter 3)

1. 由 IBM 和 Texas Instruments（德州仪器）制造的产品列表。

```shell
>>> q = (select(Product)
         .join(Product.manufacturer)
         .where(or_(
             Manufacturer.name == 'IBM',
             Manufacturer.name == 'Texas Instruments')))
>>> session.scalars(q).all()
[Product(75, "PCjr"), Product(76, "IBM PS/1"), Product(132, "TI-99/4"),
Product(133, "TI-99/4A")]
```

使用列上的 `in_()` 运算符的另一种解决方案：

```shell
>>> q = (select(Product)
         .join(Product.manufacturer)
         .where(Manufacturer.name.in_(['IBM', 'Texas Instruments'])))
```

2. 在巴西 (Brazil) 运营的制造商。

```shell
>>> q = (select(Manufacturer)
         .join(Manufacturer.products)
         .where(Product.country == 'Brazil')
         .distinct())
>>> session.scalars(q).all()
[Manufacturer(32, "Gradiente"), Manufacturer(46, "Comércio de Componentes Eletrônicos"),
Manufacturer(47, "Microdigital Eletronica"), Manufacturer(59, "Prológica")]
```

使用 `group_by()` 替代 `distinct()` 的另一种解决方案：

```shell
>>> q = (select(Manufacturer)
         .join(Manufacturer.products)
         .where(Product.country == 'Brazil')
         .group_by(Manufacturer))
```

3. 拥有名称中带“Research”一词的制造商的产品。

```shell
>>> q = (select(Product)
         .join(Product.manufacturer)
         .where(Manufacturer.name.like('%Research%')))
>>> session.scalars(q).all()
[Product(125, "ZX80"), Product(126, "ZX81"), Product(127, "ZX Spectrum"),
Product(128, "Sinclair QL")]
```

4. 制造过基于 Z80 CPU 及其任何克隆版本产品的制造商。

```shell
>>> q = (select(Manufacturer)
         .join(Manufacturer.products)
         .where(Product.cpu.like('%Z80%'))
         .distinct())
>>> session.scalars(q).all()
[ ... 39 results ... ]
```

5. 制造的产品并非基于 6502 CPU 或其任何克隆版本的制造商。

```shell
>>> q = (select(Manufacturer)
         .join(Manufacturer.products)
         .where(not_(Product.cpu.like('%8502%')))
         .distinct())
>>> session.scalars(q).all()
[ ... 76 results ... ]
```

6. 制造商及其首款产品上市的年份，按该年份排序。

```shell
>>> first_year = func.min(Product.year).label(None)
>>> q = (select(Manufacturer, first_year)
         .join(Manufacturer.products)
         .group_by(Manufacturer)
         .order_by(first_year))
>>> session.scalars(q).all()
[ ... 76 results ... ]
```

7. 在目录中有 3 到 5 款产品的制造商。

```shell
>>> q = (select(Manufacturer)
         .join(Manufacturer.products)
         .group_by(Manufacturer)
         .having(func.count(Product.id).between(3, 5)))
>>> session.scalars(q).all()
[Manufacturer(54, "Tangerine Computer Systems"), Manufacturer(63, "Sinclair Research"),
Manufacturer(60, "VEB Robotron"), Manufacturer(62, "Sharp"),
Manufacturer(44, "Memotech"), Manufacturer(9, "Atari Corporation"),
Manufacturer(57, "Pravetz"), Manufacturer(20, "Didaktik"), Manufacturer(56, "Philips")]
```

8. 运营超过 5 年的制造商。

```shell
>>> q = (select(Manufacturer)
         .join(Manufacturer.products)
         .group_by(Manufacturer)
         .having(func.max(Product.year) - func.min(Product.year) > 5))
>>> session.scalars(q).all()
[Manufacturer(34, "IBM"), Manufacturer(52, "Radio Shack"),
Manufacturer(14, "Commodore"), Manufacturer(2, "Amstrad"), Manufacturer(62, "Sharp"),
Manufacturer(9, "Atari Corporation"), Manufacturer(30, "Fujitsu"),
Manufacturer(1, "Acorn Computers Ltd"), Manufacturer(5, "Apple Computer"),
Manufacturer(8, "Atari, Inc.")]
```

---

## 第 4 章 (Chapter 4)

1. 在英国 (UK) 或美国 (USA) 制造的产品。

```shell
>>> q = (select(Product)
         .join(Product.countries)
         .where(Country.name.in_(['UK', 'USA']))
         .distinct())
```

注意：此查询需要 `distinct()` 子句，以消除两国共同制造的产品的重复项。

2. 不是在英国或美国制造的产品。由英国和/或美国与其他国家联合制造的产品应当被包含在查询结果中。

```shell
>>> q = (select(Product)
         .join(Product.countries)
         .where(not_(Country.name.in_(['UK', 'USA'])))
         .distinct())
>>> session.scalars(q).all()
[ ... 70 results ... ]
```
不使用 `in_()` 运算符的替代解决方案：
```shell
>>> q = (select(Product)
         .join(Product.countries)
         .where(Country.name != 'UK', Country.name != 'USA')
         .distinct())
```

3. 拥有基于 Z80 CPU 或其任何克隆版本产品的国家。

```shell
>>> q = (select(Country)
         .join(Country.products)
         .where(Product.cpu.like('%Z80%'))
         .distinct())
>>> session.scalars(q).all()
[Country(11, "Japan"), Country(12, "Brazil"), Country(7, "Belgium"),
Country(24, "Hungary"), Country(16, "Australia"), Country(4, "Netherlands"),
Country(1, "UK"), Country(3, "USA"), Country(25, "Norway"),
Country(21, "East Germany"), Country(5, "Romania"), Country(22, "Portugal"),
Country(6, "Hong Kong"), Country(9, "USSR"), Country(14, "Sweden"),
Country(8, "Czechoslovakia"), Country(23, "Poland")]
```

4. 拥有 20 世纪 70 年代制造的产品的国家，按字母顺序排列。

```shell
>>> q = (select(Country)
         .join(Country.products)
         .where(Product.year.between(1970, 1979))
         .order_by(Country.name)
         .distinct())
>>> session.scalars(q).all()
[Country(11, "Japan"), Country(14, "Sweden"), Country(3, "USA")]
```

5. 拥有产品数量最多的 5 个国家。如果存在并列情况，查询应按字母顺序挑选国家。

```shell
>>> product_count = func.count(Product.id).label(None)
>>> q = (select(Country, product_count)
         .join(Country.products)
         .group_by(Country)
         .order_by(product_count.desc(), Country.name)
         .limit(5))
>>> session.execute(q).all()
[(Country(3, "USA"), 51), (Country(1, "UK"), 36), (Country(11, "Japan"), 12),
(Country(6, "Hong Kong"), 6), (Country(22, "Portugal"), 6)]
```

6. 在英国或美国拥有 3 款以上产品的制造商。

```shell
>>> product_count = func.count(Product.id.distinct()).label(None)
>>> q = (select(Manufacturer, product_count)
         .join(Manufacturer.products)
         .join(Product.countries)
         .where(Country.name.in_(['UK', 'USA']))
         .group_by(Manufacturer)
         .having(product_count > 3))
>>> session.execute(q).all()
[(Manufacturer(1, "Acorn Computers Ltd"), 6), (Manufacturer(2, "Amstrad"), 7),
(Manufacturer(5, "Apple Computer"), 6), (Manufacturer(8, "Atari, Inc."), 7),
(Manufacturer(14, "Commodore"), 10), (Manufacturer(52, "Radio Shack"), 6),
(Manufacturer(63, "Sinclair Research"), 4), (Manufacturer(70, "Timex Sinclair"), 4)]
```

7. 在超过一个国家拥有产品的制造商。

```shell
>>> country_count = func.count(Country.id.distinct()).label(None)
>>> q = (select(Manufacturer, country_count)
         .join(Manufacturer.products)
         .join(Product.countries)
         .group_by(Manufacturer)
         .having(country_count > 1))
>>> session.execute(q).all()
[(Manufacturer(70, "Timex Sinclair"), 4)]
```

8. 由英国和美国联合制造的产品。

```shell
>>> q = (select(Product)
         .join(Product.countries)
         .where(Country.name.in_(['UK', 'USA']))
         .group_by(Product)
         .having(func.count(Country.id) > 1))
>>> session.execute(q).all()
[(Product(138, "Timex Sinclair 1000"),), (Product(139, "Timex Sinclair 1500"),),
(Product(140, "Timex Sinclair 2048"),), (Product(142, "Timex Computer 2068"),)]
```

注意：使此查询生效的技巧是 `where()` 子句过滤掉了不是在感兴趣的这两个国家制造的任何产品，因此在按产品分组后，任何行数为 2 的产品都必定与这两个国家均有关联。

---

## 第 5 章 (Chapter 5)

1. 订单总额高于 $300 的订单，按销售金额从高到低降序排列。

```shell
>>> order_total = func.sum(OrderItem.unit_price * OrderItem.quantity).label(None)
>>> q = (select(Order, order_total)
         .join(Order.order_items)
         .group_by(Order)
         .having(order_total > 300)
         .order_by(order_total.desc()))
>>> session.execute(q).all()
[ ... 50 results ... ]
```

2. 包含一台或多台 ZX81 电脑的订单。

```shell
>>> q = (select(Order)
         .join(Order.order_items)
         .join(OrderItem.product)
         .where(Product.name == 'ZX81'))
>>> session.scalars(q).all()
[ ... 3 results ... ]
```

一个可能更高效的解决方案，使用两个查询，但少了一次连接 (join)：

```shell
>>> zx81 = session.scalar(
        select(Product)
        .where(Product.name == 'ZX81'))
>>> q = (select(Order)
         .join(Order.order_items)
         .where(OrderItem.product == zx81))
```

3. 包含 Amstrad 制造的产品的订单。

```shell
>>> q = (select(Order)
         .join(Order.order_items)
         .join(OrderItem.product)
         .join(Product.manufacturer)
         .where(Manufacturer.name == 'Amstrad')
         .distinct())
>>> session.scalars(q).all()
[ ... 30 results ... ]
```

少一次连接的替代版本：

```shell
>>> amstrad = session.scalar(
        select(Manufacturer)
        .where(Manufacturer.name == 'Amstrad'))
>>> q = (select(Order)
         .join(Order.order_items)
         .join(OrderItem.product)
         .where(Product.manufacturer == amstrad)
         .distinct())
```

注意：这里必须使用 `distinct()` 以消除那些包含两个或更多该制造商产品订单项的重复订单。

4. 在 2022 年 12 月 25 日下单、且包含两个或以上订单项的订单。

```shell
>>> q = (select(Order)
         .join(Order.order_items)
         .where(Order.timestamp.between(
             datetime(2022, 12, 25), datetime(2022, 12, 26)))
         .group_by(Order)
         .having(func.count(Order.id) >= 2))
>>> session.scalars(q).all()
[ ... 4 results ... ]
```

注意，从技术上讲，上述查询也会提取在 12 月 26 日 00:00:00.0 准确生成的订单，因为 `between()` 运算符包含起始和结束值。可以使用 `extract()` 函数构建更准确（但也更长）的查询：

```shell
>>> q = (select(Order)
         .join(Order.order_items)
         .where(
             func.extract('day', Order.timestamp) == 25,
             func.extract('month', Order.timestamp) == 12,
             func.extract('year', Order.timestamp) == 2022)
         .group_by(Order)
         .having(func.count(Order.id) >= 2))
>>> session.scalars(q).all()
```

5. 客户以及他们的首次与最后一次下单的日期和时间。提示：`min()` 和 `max()` 函数对这个查询有帮助。

```shell
>>> q = (select(Customer, func.min(Order.timestamp), func.max(Order.timestamp))
         .join(Customer.orders)
         .group_by(Customer))
>>> session.execute(q).all()
[ ... 2754 results ... ]
```

6. 销售额最高的前 5 家制造商，按销售金额降序排列。

```shell
>>> order_total = func.sum(OrderItem.unit_price * OrderItem.quantity).label(None)
>>> q = (select(Manufacturer, order_total)
         .join(Manufacturer.products)
         .join(Product.order_items)
         .group_by(Manufacturer)
         .order_by(order_total.desc())
         .limit(5))
>>> session.execute(q).all()
[(Manufacturer(14, "Commodore"), 281666.6599999996),
(Manufacturer(63, "Sinclair Research"), 122582.61999999928),
(Manufacturer(5, "Apple Computer"), 34169.33000000025),
(Manufacturer(1, "Acorn Computers Ltd"), 14018.28000000003),
(Manufacturer(8, "Atari, Inc."), 3154.7399999999984)]
```

7. 产品、产品的平均星级评分以及其评论数量，按评论数量降序排列。

```shell
>>> product_rating = func.avg(ProductReview.rating).label(None)
>>> review_count = func.count(ProductReview.rating).label(None)
>>> q = (select(Product, product_rating, review_count)
         .join(Product.reviews)
         .group_by(Product)
         .order_by(review_count.desc()))
>>> session.execute(q).all()
[ ... 125 results ... ]
```

上面的解决方案不包含没有评论的产品。要包含这些缺失的产品，必须将连接升级为左外连接 (left outer join)：

```shell
>>> q = (select(Product, product_rating, review_count)
         .join(Product.reviews, isouter=True)
         .group_by(Product)
         .order_by(review_count.desc()))
>>> session.execute(q).all()
[ ... 149 results ... ]
```

8. 产品及其平均星级评分，但仅计入包含书面文字点评内容的评论。

```shell
>>> product_rating = func.avg(ProductReview.rating).label(None)
>>> q = (select(Product, product_rating)
         .join(Product.reviews)
         .where(ProductReview.comment != None)
         .group_by(Product))
>>> session.execute(q).all()
[ ... 70 results ... ]
```

9. Commodore 64 电脑在 2022 年各个月份中的平均星级评分。

```shell
>>> month = func.extract('month', ProductReview.timestamp).label(None)
>>> year = func.extract('year', ProductReview.timestamp).label(None)
>>> product_rating = func.avg(ProductReview.rating).label(None)
>>> q = (select(year, month, product_rating)
         .join(ProductReview.product)
         .where(Product.name == 'Commodore 64')
         .group_by(year, month)
         .order_by(year, month))
>>> session.execute(q).all()
[(2022, 1, 4.294117647058823), (2022, 2, 3.6551724137931036),
(2022, 3, 3.4375), (2022, 4, 3.975609756097561), (2022, 5, 3.317073170731707),
(2022, 6, 3.6774193548387095), (2022, 7, 3.606060606060606),
(2022, 8, 3.973684210526316), (2022, 9, 3.6666666666666665), (2022, 10, 3.9375),
(2022, 11, 3.8958333333333335), (2022, 12, 3.6)]
```
像之前的练习一样，如果提前获取了产品，就可以移除该连接：
```shell
>>> c64 = session.scalar(select(Product).where(Product.name == 'Commodore 64'))
>>> q = (select(year, month, product_rating)
         .where(ProductReview.product == c64)
         .group_by(year, month)
         .order_by(year, month))
```

10. 客户以及他们给某款产品给出的最低和最高星级评分，按客户姓名按字母顺序排列。

```shell
>>> min_rating = func.min(ProductReview.rating).label(None)
>>> max_rating = func.max(ProductReview.rating).label(None)
>>> q = (select(Customer, min_rating, max_rating)
         .join(Customer.product_reviews)
         .group_by(Customer)
         .order_by(Customer.name))
>>> session.execute(q).all()
[ ... 931 results ... ]
```

11. 制造商及其产品的平均星级评分，按评分从高到低排序。

```shell
>>> product_rating = func.avg(ProductReview.rating).label(None)
>>> q = (select(Manufacturer, product_rating)
         .join(Manufacturer.products)
         .join(Product.reviews)
         .group_by(Manufacturer)
         .order_by(product_rating.desc()))
>>> session.execute(q).all()
[ ... 68 results ... ]
```

上述解决方案仅报告至少有一款产品被评分过的制造商。要包含没有任何被评分产品的制造商，必须将连接升级为左外连接：

```shell
>>> q = (select(Manufacturer, product_rating)
         .join(Manufacturer.products, isouter=True)
         .join(Product.reviews, isouter=True)
         .group_by(Manufacturer)
         .order_by(product_rating.desc()))
>>> session.execute(q).all()
[ ... 76 results ... ]
```

12. 产品的所属国家及其对应产品的平均星级评分，按评分从高到低排序。

```shell
>>> product_rating = func.avg(ProductReview.rating).label(None)
>>> q = (select(Country, product_rating)
         .join(Country.products)
         .join(Product.reviews)
         .group_by(Country)
         .order_by(product_rating.desc()))
>>> session.execute(q).all()
[ ... 23 results ... ]
```

同上，仅包含至少有一款被评分产品的国家。要添加没有评分的国家，必须使用左外连接：

```shell
>>> q = (select(Country, product_rating)
         .join(Country.products, isouter=True)
         .join(Product.reviews, isouter=True)
         .group_by(Country)
         .order_by(product_rating.desc()))
>>> session.execute(q).all()
[ ... 25 results ... ]
```

---

## 第 6 章 (Chapter 6)

1. 2020 年 3 月页面浏览量超过 40 次的博客文章。

```shell
>>> q = (select(BlogArticle)
         .join(BlogArticle.views)
         .where(BlogView.timestamp.between(
             datetime(2020, 3, 1), datetime(2020, 4, 1)))
         .group_by(BlogArticle)
         .having(func.count(BlogView.id) > 50))
>>> session.execute(q).all()
[(BlogArticle(143, "Evening however issue"),)]
```

2. 翻译数量最多的博客文章。如果出现平局，则返回按字母顺序排在最前面的文章。

```shell
>>> TranslatedBlogArticle = aliased(BlogArticle)
>>> q = (select(BlogArticle , func.count(BlogArticle.id))
         .join(TranslatedBlogArticle.translation_of)
         .group_by(BlogArticle)
         .order_by(func.count(BlogArticle.id).desc(), BlogArticle.title)
         .limit(1))
>>> session.scalar(q)
BlogArticle(63, "Business seven ability cup church similar itself")
```

3. 2022 年 3 月的页面浏览量，按语言分类。

```shell
>>> page_views = func.count(BlogView.id).label(None)
>>> q = (select(Language, page_views)
         .join(Language.blog_articles)
         .join(BlogArticle.views)
         .where(BlogView.timestamp.between(
             datetime(2022, 3, 1), datetime(2022, 4, 1)))
         .group_by(Language)
         .order_by(page_views.desc()))
>>> session.execute(q).all()
[(Language(1, "English"), 2155), (Language(3, "French"), 512),
(Language(2, "German"), 417), (Language(6, "Portuguese"), 404),
(Language(5, "Spanish"), 305), (Language(4, "Italian"), 283)]
```

4. 按文章分类的页面浏览量，仅考虑德语内容。

```shell
>>> page_views = func.count(BlogView.id).label(None)
>>> q = (select(BlogArticle, page_views)
         .join(BlogArticle.views)
         .join(BlogArticle.language)
         .where(Language.name == 'German')
         .group_by(BlogArticle)
         .order_by(page_views.desc()))
>>> session.execute(q).all()
[ ... 21 results ... ]
```

5. 2022 年 1 月至 12 月期间的每月页面浏览量。

```shell
>>> month = func.extract('month', BlogView.timestamp).label(None)
>>> year = func.extract('year', BlogView.timestamp).label(None)
>>> page_views = func.count(BlogView.id).label(None)
>>> q = (select(year, month, page_views)
         .where(BlogView.timestamp.between(
             datetime(2022, 1, 1), datetime(2023, 1, 1)))
         .group_by(year, month)
         .order_by(year, month))
>>> session.execute(q).all()
[(2022, 1, 3649), (2022, 2, 3287), (2022, 3, 4076), (2022, 4, 3820),
(2022, 5, 4034), (2022, 6, 3659), (2022, 7, 3900), (2022, 8, 3705),
(2022, 9, 3639), (2022, 10, 4066), (2022, 11, 4034), (2022, 12, 3925)]
```

6. 2022 年 2 月的每日页面浏览量。

```shell
>>> day = func.extract('day', BlogView.timestamp).label(None)
>>> month = func.extract('month', BlogView.timestamp).label(None)
>>> year = func.extract('year', BlogView.timestamp).label(None)
>>> page_views = func.count(BlogView.id).label(None)
>>> q = (select(year, month, day, page_views)
         .where(BlogView.timestamp.between(
             datetime(2022, 2, 1), datetime(2022, 3, 1)))
         .group_by(year, month, day)
         .order_by(year, month, day))
>>> session.execute(q).all()
[ ... 28 results ... ]
```