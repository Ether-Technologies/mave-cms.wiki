# API Documentation

## REST API
- **Endpoint:** `/api/v1/pages`
- **Methods:** `GET`, `POST`, `PUT`, `DELETE`
- **Authentication:** Bearer Token (JWT)

## GraphQL API
- **Endpoint:** `/graphql`
- **Query Example:**
   ```graphql
   query GetPage($id: ID!) {
     page(id: $id) {
       title
       content
       components {
         type
         data
       }
     }
   }
