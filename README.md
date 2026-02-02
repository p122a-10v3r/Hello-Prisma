# 🌱✨ Prisma TypeScript Quickstart Guide

## 📋 Overview

Welcome to the **Prisma TypeScript Quickstart**! 🚀

In this guide, you’ll:

- ⚡ Set up a TypeScript project with Prisma
- 🗄️ Connect to a Postgres database
- 🧑‍💻 Write and run your first queries

Let’s get started and make database development fun! 😎

---

## ⚙️ Project Setup

1. **Create a new project folder:**

   ```bash
   mkdir hello-prisma
   cd hello-prisma
   ```

2. **Initialize TypeScript:**

   ```bash
   npm init -y
   npm install typescript tsx @types/node --save-dev
   npx tsc --init
   ```

---

## 📦 Install Dependencies

Install required packages:

```bash
npm install prisma @types/node @types/pg --save-dev
npm install @prisma/client @prisma/adapter-pg pg dotenv
```

> **What are these for?**
>
> - `prisma` – CLI for migrations and codegen
> - `@prisma/client` – Query your database
> - `@prisma/adapter-pg` – Connect Prisma to Postgres
> - `pg` – Postgres driver
> - `dotenv` – Load environment variables

---

## 🛠️ Configure ESM Support

Update your `tsconfig.json`:

```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "bundler",
    "target": "ES2023",
    "strict": true,
    "esModuleInterop": true,
    "ignoreDeprecations": "6.0"
  }
}
```

And your `package.json`:

```json
{
  "type": "module"
}
```

---

## 🗄️ Initialize Prisma ORM

Run:

```bash
npx prisma init --db --output ../generated/prisma
```

> **Info:** Answer the prompts to set up your database. This creates your Prisma schema and config files.

---

## 📝 Define Your Data Model

Edit `prisma/schema.prisma`:

```prisma
model User {
   id      Int     @id @default(autoincrement())
   email   String  @unique
   name    String?
   posts   Post[]
}

model Post {
   id        Int     @id @default(autoincrement())
   title     String
   content   String?
   published Boolean @default(false)
   author    User    @relation(fields: [authorId], references: [id])
   authorId  Int
}
```

---

## 🔄 Migrate & Generate Client

Create your first migration:

```bash
npx prisma migrate dev --name init
```

Generate the Prisma Client:

```bash
npx prisma generate
```

---

## 🧑‍💻 Instantiate Prisma Client

Create `src/lib/prisma.ts`:

```ts
import "dotenv/config";
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "../generated/prisma/client";

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL });
const prisma = new PrismaClient({ adapter });

export { prisma };
```

---

## ✨ Write Your First Query

Create `script.ts`:

```ts
import { prisma } from "./lib/prisma";

async function main() {
  // Create a new user with a post
  const user = await prisma.user.create({
    data: {
      name: "Alice",
      email: "alice@prisma.io",
      posts: {
        create: {
          title: "Hello World",
          content: "This is my first post!",
          published: true,
        },
      },
    },
    include: { posts: true },
  });
  console.log("Created user:", user);

  // Fetch all users with their posts
  const allUsers = await prisma.user.findMany({ include: { posts: true } });
  console.log("All users:", JSON.stringify(allUsers, null, 2));
}

main()
  .then(() => prisma.$disconnect())
  .catch(async (e) => {
    console.error(e);
    await prisma.$disconnect();
    process.exit(1);
  });
```

Run it:

```bash
npx tsx script.ts
```

You should see the created user and all users printed to the console!

---

## 🖥️ Explore with Prisma Studio

Launch the visual editor:

```bash
npx prisma studio --config ./prisma.config.ts
```

This opens a web interface where you can view and edit your data.
