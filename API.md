swagger: '2.0'
info:
  title: AstroVisor API
  description: Move your app forward with the AstroVisor API
  version: 1.0.0
schemes:
  - http
basePath: /api
produces:
  - application/json
paths:
  /planets:
    get:
      summary: Planets list
      description: |
        
      parameters:
        - name: id
          in: path
          required: false
          type: number
          format: double
        - name: name
          in: query
          required: true
          type: string
      responses:
        '200':
          description: An array of planets
          schema:
            type: array
            items:
              $ref: '#/definitions/Planet'
        default:
          description: Unexpected error
          schema:
            $ref: '#/definitions/Error'
  /commerces:
    get:
      parameters:
        - name: name
          in: query
          type: string
          required: false
        - name: planet
          in: query
          type: string
          required: false
        - name: user
          in: query
          type: string
          required: false
      responses:
        '200':
          description: a list of commerces
          schema:
            type: array
            items:
              $ref: '#/definitions/Commerce'
  /me:
    get:
      summary: User Profile
      responses:
        '200':
          description: Profile information for a user
          schema:
            $ref: '#/definitions/Profile'
        default:
          description: Unexpected error
          schema:
            $ref: '#/definitions/Error'
  /auth:
    post:
      parameters:
        - name: authInfo
          in: body
          required: true
          schema:
            $ref: '#/definitions/AuthInfo'
      responses:
        '200':
          description: return the auth details
          schema:
            $ref: '#/definitions/AuthResponse'
        default:
          description: Unexpected error
          schema:
            $ref: '#/definitions/Error'
definitions:
  Planet:
    type: object
    properties:
      id:
        type: string
      name:
        type: string
        description: Planet name.
      age:
        type: number
      image:
        type: string
        description: Image URL representing the product.
  Commerce:
    type: object
    properties:
      id:
        type: number
      name:
        type: string
  Profile:
    type: object
    properties:
      first_name:
        type: string
      last_name:
        type: string
  AuthInfo:
    type: object
    properties:
      username:
        type: string
      password:
        type: string
  AuthResponse:
    type: object
    properties:
      username:
        type: string
      roles:
        type: array
        items:
          enum: ["ADMIN", "USER"]       
      token_type: 
        type: string
      access_token:
        type: string
  Error:
    type: object
    properties:
      code:
        type: integer
        format: int32
      message:
        type: string