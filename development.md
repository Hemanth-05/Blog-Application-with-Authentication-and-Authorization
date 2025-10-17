# Step by Step process of developing the application (User Authorization and Authentication)

1. Defined prisma.schema and models in that.
2. Created a database with name userAuth_db and connected to it.
3. Installed prisma from npm and ran the following command
``` bash
npx prisma migrate dev
```
4. Then create seed.js inside prisma folder, this file is used to populate the database. Then run the seed.js file. Make sure you are in the root folder.
```bash
node prisma/seed.js
```
5. Then run 
``` bash
npx prisma studio
```
npx prisma studio opens an interactive web UI to explore your database. It connects using your schema.prisma and lets you view, add, edit, or delete records. Think of it as a lightweight admin panel for your Prisma models.