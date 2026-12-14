# Лабораторная работа: Создание Full-Stack Todo-приложения с использованием Next.js, Drizzle ORM и Neon Postgres

## Цель работы
В рамках этой лабораторной работы вы создадите полноценное full-stack приложение для управления списком задач (Todo-приложение) с сохранением данных. Вы подключите фронтенд на базе Next.js к бессерверной базе данных PostgreSQL (Neon) с помощью Drizzle ORM, опишете схему базы данных, выполните миграции и реализуете серверные действия (Server Actions) в Next.js для выполнения CRUD-операций (создание, чтение, обновление, удаление).

## Предварительные требования
* Установленный на вашем компьютере **Node.js** (версии 18 и выше)
* Бесплатный аккаунт на платформе [Neon](https://neon.tech/)
* Базовые знания React, TypeScript и Tailwind CSS

---

## Часть 1: Инициализация проекта и установка зависимостей

1. **Создайте новый проект Next.js** с поддержкой TypeScript и Tailwind CSS:
   ```bash
   npx create-next-app@latest drizzle-todo --typescript
   cd drizzle-todo
   ```
   *(При настройке согласитесь со стандартными параметрами для Tailwind CSS, ESLint, директории `src/` и App Router.)*

2. **Установите Drizzle ORM, Drizzle Kit, драйвер Neon и `dotenv`:**
   ```bash
   npm install drizzle-orm@rc @neondatabase/serverless dotenv
   npm install -D drizzle-kit@rc
   ```
   *(Примечание: если при установке возникнут конфликты зависимостей, добавьте флаг `--legacy-peer-deps` в конец команды.)*

---

## Часть 2: Настройка базы данных и конфигурация Drizzle

1. **Создайте базу данных в Neon:**
   * Войдите в консоль Neon (Neon Console) и нажмите **New Project**.
   * Укажите название проекта (например, `todo-lab`) и запомните имя базы данных по умолчанию (`neondb`).
   * Перейдите в раздел **Connection Details** и скопируйте строку подключения к PostgreSQL (Connection String).

2. **Настройте переменные окружения:**
   * Создайте файл `.env` в корневой директории проекта и вставьте скопированную строку подключения:
     ```env
     DATABASE_URL=postgres://username:password@ep-example.us-east-2.aws.neon.tech/neondb
     ```

3. **Подключите Drizzle к Neon:**
   * Создайте папку `src/db` и добавьте в неё файл `src/db/drizzle.ts`:
     ```typescript
     import { config } from "dotenv";
     import { drizzle } from "drizzle-orm/neon-http";

     config({ path: ".env" });

     export const db = drizzle(process.env.DATABASE_URL!);
     ```

4. **Определите схему базы данных:**
   * Создайте файл `src/db/schema.ts`, чтобы описать структуру таблицы `todo`:
     ```typescript
     import { integer, text, boolean, pgTable } from "drizzle-orm/pg-core";

     export const todo = pgTable("todo", {
       id: integer("id").primaryKey(),
       text: text("text").notNull(),
       done: boolean("done").default(false).notNull(),
     });
     ```

5. **Настройте Drizzle Kit:**
   * Создайте файл `drizzle.config.ts` в корне проекта:
     ```typescript
     import { config } from "dotenv";
     import { defineConfig } from "drizzle-kit";

     config({ path: ".env" });

     export default defineConfig({
       schema: "./src/db/schema.ts",
       out: "./migrations",
       dialect: "postgresql",
       dbCredentials: {
         url: process.env.DATABASE_URL!,
       },
     });
     ```

6. **Примените схему к базе данных Neon:**
   * Сгенерируйте SQL-файл миграции и примените его к удалённой базе данных Neon:
     ```bash
     npx drizzle-kit generate
     npx drizzle-kit migrate
     ```
   * *Контрольная точка:* Откройте консоль Neon, перейдите в раздел **Tables** и убедитесь, что таблица `todo` создана со столбцами `id`, `text` и `done`.

---

## Часть 3: Серверные действия (Server Actions)

1. Создайте файл `src/actions/todoAction.ts`.
2. Добавьте директиву `"use server"` в начале файла и реализуйте пять серверных функций для взаимодействия с базой данных и обновления кэша Next.js:

```typescript
"use server";

import { eq, not } from "drizzle-orm";
import { revalidatePath } from "next/cache";
import { db } from "@/db/drizzle";
import { todo } from "@/db/schema";

export const getData = async () => {
  const data = await db.select().from(todo);
  return data;
};

export const addTodo = async (id: number, text: string) => {
  await db.insert(todo).values({
    id: id,
    text: text,
  });
};

export const deleteTodo = async (id: number) => {
  await db.delete(todo).where(eq(todo.id, id));
  revalidatePath("/");
};

export const toggleTodo = async (id: number) => {
  await db
    .update(todo)
    .set({
      done: not(todo.done),
    })
    .where(eq(todo.id, id));
  revalidatePath("/");
};

export const editTodo = async (id: number, text: string) => {
  await db
    .update(todo)
    .set({
      text: text,
    })
    .where(eq(todo.id, id));
  revalidatePath("/");
};
```

---

## Часть 4: Типы TypeScript и компоненты пользовательского интерфейса

1. **Создайте файл с типами TypeScript:**
   * Создайте файл `src/types/todoType.ts`:
     ```typescript
     export type todoType = {
       id: number;
       text: string;
       done: boolean;
     };
     ```

2. **Создайте компонент отдельной задачи (`src/components/todo.tsx`):**
   * Этот клиентский компонент отвечает за отображение одной задачи, переключение статуса выполнения (чекбокс), редактирование текста на месте и удаление:
     ```tsx
     "use client";

     import { ChangeEvent, FC, useState } from "react";
     import { todoType } from "@/types/todoType";

     interface Props {
       todo: todoType;
       changeTodoText: (id: number, text: string) => void;
       toggleIsTodoDone: (id: number, done: boolean) => void;
       deleteTodoItem: (id: number) => void;
     }

     const Todo: FC<Props> = ({
       todo,
       changeTodoText,
       toggleIsTodoDone,
       deleteTodoItem,
     }) => {
       const [editing, setEditing] = useState(false);
       const [text, setText] = useState(todo.text);
       const [isDone, setIsDone] = useState(todo.done);

       const handleTextChange = (e: ChangeEvent<HTMLInputElement>) => {
         setText(e.target.value);
       };

       const handleIsDone = async () => {
         toggleIsTodoDone(todo.id, !isDone);
         setIsDone((prev) => !prev);
       };

       const handleEdit = () => setEditing(true);

       const handleSave = async () => {
         changeTodoText(todo.id, text);
         setEditing(false);
       };

       const handleCancel = () => {
         setEditing(false);
         setText(todo.text);
       };

       const handleDelete = () => {
         if (confirm("Вы уверены, что хотите удалить эту задачу?")) {
           deleteTodoItem(todo.id);
         }
       };

       return (
         <div className="flex items-center gap-2 p-4 border-gray-200 border-solid border rounded-lg">
           <input
             type="checkbox"
             className="text-blue-200 rounded-sm h-4 w-4"
             checked={isDone}
             onChange={handleIsDone}
           />
           <input
             type="text"
             value={text}
             onChange={handleTextChange}
             readOnly={!editing}
             className={`${
               todo.done ? "line-through" : ""
             } outline-none read-only:border-transparent focus:border border-gray-200 rounded px-2 py-1 w-full`}
           />
           <div className="flex gap-1 ml-auto">
             {editing ? (
               <button
                 onClick={handleSave}
                 className="bg-green-600 text-green-50 rounded px-2 w-14 py-1"
               >
                 Save
               </button>
             ) : (
               <button
                 onClick={handleEdit}
                 className="bg-blue-400 text-blue-50 rounded w-14 px-2 py-1"
               >
                 Edit
               </button>
             )}
             {editing ? (
               <button
                 onClick={handleCancel}
                 className="bg-red-400 w-16 text-red-50 rounded px-2 py-1"
               >
                 Close
               </button>
             ) : (
               <button
                 onClick={handleDelete}
                 className="bg-red-400 w-16 text-red-50 rounded px-2 py-1"
               >
                 Delete
               </button>
             )}
           </div>
         </div>
       );
     };

     export default Todo;
     ```

3. **Создайте компонент формы добавления задачи (`src/components/addTodo.tsx`):**
   * Создайте файл `src/components/addTodo.tsx` для добавления новых задач:
     ```tsx
     "use client";

     import { ChangeEvent, FC, useState } from "react";

     interface Props {
       createTodo: (value: string) => void;
     }

     const AddTodo: FC<Props> = ({ createTodo }) => {
       const [input, setInput] = useState("");

       const handleInput = (e: ChangeEvent<HTMLInputElement>) => {
         setInput(e.target.value);
       };

       const handleAdd = async () => {
         createTodo(input);
         setInput("");
       };

       return (
         <div className="w-full flex gap-1 mt-2">
           <input
             type="text"
             className="w-full px-2 py-1 border border-gray-200 rounded outline-none"
             onChange={handleInput}
             value={input}
           />
           <button
             className="flex items-center justify-center bg-green-600 text-green-50 rounded px-2 h-9 w-14 py-1"
             onClick={handleAdd}
           >
             Add
           </button>
         </div>
       );
     };

     export default AddTodo;
     ```

4. **Создайте компонент контейнера списка задач (`src/components/todos.tsx`):**
   * Создайте файл `src/components/todos.tsx` для управления состоянием списка на клиенте и вызова серверных действий:
     ```tsx
     "use client";

     import { FC, useState } from "react";
     import { todoType } from "@/types/todoType";
     import Todo from "./todo";
     import AddTodo from "./addTodo";
     import {
       addTodo,
       deleteTodo,
       editTodo,
       toggleTodo,
     } from "@/actions/todoAction";

     interface Props {
       todos: todoType[];
     }

     const Todos: FC<Props> = ({ todos }) => {
       const [todoItems, setTodoItems] = useState<todoType[]>(todos);

       const createTodo = (text: string) => {
         const id = (todoItems.at(-1)?.id || 0) + 1;
         addTodo(id, text);
         setTodoItems((prev) => [...prev, { id: id, text, done: false }]);
       };

       const changeTodoText = (id: number, text: string) => {
         setTodoItems((prev) =>
           prev.map((todo) => (todo.id === id ? { ...todo, text } : todo))
         );
         editTodo(id, text);
       };

       const toggleIsTodoDone = (id: number) => {
         setTodoItems((prev) =>
           prev.map((todo) =>
             todo.id === id ? { ...todo, done: !todo.done } : todo
           )
         );
         toggleTodo(id);
       };

       const deleteTodoItem = (id: number) => {
         setTodoItems((prev) => prev.filter((todo) => todo.id !== id));
         deleteTodo(id);
       };

       return (
         <main className="flex mx-auto max-w-xl w-full min-h-screen flex-col items-center p-16">
           <div className="text-5xl font-medium">To-do app</div>
           <div className="w-full flex flex-col mt-8 gap-2">
             {todoItems.map((todo) => (
               <Todo
                 key={todo.id}
                 todo={todo}
                 changeTodoText={changeTodoText}
                 toggleIsTodoDone={toggleIsTodoDone}
                 deleteTodoItem={deleteTodoItem}
               />
             ))}
           </div>
           <AddTodo createTodo={createTodo} />
         </main>
       );
     };

     export default Todos;
     ```

5. **Подключите главную страницу (`src/app/page.tsx`):**
   * Замените содержимое файла `src/app/page.tsx`, чтобы серверный компонент загружал начальные записи из PostgreSQL и передавал их в `<Todos/>`:
     ```tsx
     import { getData } from "@/actions/todoAction";
     import Todos from "@/components/todos";

     export default async function Home() {
       const data = await getData();
       return <Todos todos={data} />;
     }
     ```

---

## Часть 5: Проверка работы и сдача задания

1. **Запустите сервер для разработки:**
   ```bash
   npm run dev
   ```
2. **Протестируйте все CRUD-операции** по адресу `http://localhost:3000`:
   * Добавьте не менее трёх задач.
   * Измените текст одной из задач и нажмите **Save**.
   * Отметьте одну задачу как выполненную с помощью чекбокса.
   * Обновите страницу в браузере, чтобы убедиться, что все изменения сохраняются в базе данных Neon.
   * Удалите одну задачу.
3. **Требования к сдаче работы:**
   * Отправьте ссылку на ваш GitHub-репозиторий (убедитесь, что файл `.env` добавлен в `.gitignore` и не загружен в репозиторий).
   * Приложите скриншот заполненной таблицы `todo` из консоли Neon (Neon Console).



###
https://orm.drizzle.team/docs/tutorials/drizzle-nextjs-neon