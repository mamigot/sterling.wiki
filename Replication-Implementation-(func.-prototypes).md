# FE

## `runserver.cpp`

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

// modify an entry in `rmTodos`
// (called by the same FE process):
// - send it to the backup FEs
// - wait for confirmation that they've added it
// - modify `rmTodos` using its mutex
enum RMTodoInstruction {Add, Delete};
void localSetRMTodo(const RMTodoInstruction& inst, const string request, int RMport);

// modify an entry in `rmTodos`
// (called by an external FE process --this may be a backup):
// - listens for other FEs to tell it to modify its copy of `rmTodos`
// - upon receiving such a request, it modifies the map
// - replies to the request after modifying it
void remoteSetRMTodo();
```

# RM