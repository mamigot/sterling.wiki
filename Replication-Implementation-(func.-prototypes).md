# .cpp

## FE

### `runserver.cpp`

```
// maps requests' texts to vectors of port numbers whose confirmations it's still waiting for
map<string, vector<int>> rmTodos;
mutex rmTodosAccess; // use when modifying rmTodos

// waits for and dispatches user requests
void userRequestDispatcher();

// handle a user request:
// - send request to primary RM
// - wait for confirmation that the primary RM has received it
// - tell the user that the RM has received it
// - add the request to the map, `rmTodos`
void handleUserRequest(int connfd);

// add an entry to `rmTodos`:
// - send it to the backup FEs
// - wait for confirmation that they've added it
// - modify `rmTodos` using its mutex
void addRMTodo(const string request, int RMport);

// delete an entry from `rmTodos`:
// - send it to the backup FEs
// - wait for confirmation that they've deleted it
// - modify `rmTodos` using its mutex
void deleteRMTodo(const string request, int RMport);
```

## RM

# Prototypes