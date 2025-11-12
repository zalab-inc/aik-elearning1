# Prisma Setup

This project uses Prisma as its ORM with SQLite database.

## Setup Complete

✅ Prisma packages installed (`prisma` and `@prisma/client`)
✅ Prisma schema created at `prisma/schema.prisma`
✅ Database configuration set up in `.env`
✅ User model defined

## User Model

The User model includes:
- `id`: Unique identifier (CUID)
- `email`: Unique email address
- `name`: Optional user name
- `password`: User password (should be hashed in production)
- `createdAt`: Timestamp of user creation
- `updatedAt`: Auto-updated timestamp

## Next Steps (Run Locally)

Due to network restrictions in the current environment, you'll need to run these commands locally:

```bash
# Generate Prisma Client
pnpm prisma generate

# Create and run migrations
pnpm prisma migrate dev --name init

# Open Prisma Studio to view/edit data
pnpm prisma studio
```

## Usage

Import and use Prisma client in your app:

```typescript
import { prisma } from '@/lib/prisma'

// Example: Create a user
const user = await prisma.user.create({
  data: {
    email: 'user@example.com',
    name: 'John Doe',
    password: 'hashed_password_here', // Remember to hash passwords!
  },
})

// Example: Find all users
const users = await prisma.user.findMany()

// Example: Find user by email
const user = await prisma.user.findUnique({
  where: { email: 'user@example.com' },
})
```

## Database Location

The SQLite database will be created at `prisma/dev.db` when you run the migrations.
