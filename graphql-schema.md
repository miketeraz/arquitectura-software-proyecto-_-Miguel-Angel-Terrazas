# Esquema GraphQL

## Descripción
Este documento define el esquema GraphQL del sistema para la gestión de usuarios.

## Tipo Usuario

type User {
  id: ID!
  name: String!
  email: String!
  createdAt: String
}

## Queries

type Query {
  users: [User]
  user(id: ID!): User
}

## Mutations

type Mutation {
  createUser(name: String!, email: String!): User
  updateUser(id: ID!, name: String, email: String): User
  deleteUser(id: ID!): Boolean
}
