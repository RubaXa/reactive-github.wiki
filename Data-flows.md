v0.1.0
-----
1. `configStream`: `object`
2. `sessionStream`: `localStorage`
3. `routerStream`: `location` + `hashchange`
4. `authUserStream`:
  - `sessionStream.token`
    - `true`: `usersHub.get(sessionStream.user)`
    - `false`: `null`
5. `viewUserStream`: `usersHub.get(routeStream.params.user)`
