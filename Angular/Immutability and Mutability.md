#angular
## Definitions

### Immutable

The existing state is not changed but replaced by a new version.  
This can be achieved with:

- `Object.freeze()` (JavaScript runtime level)
    
- `as const` (TypeScript type level)
    

**Characteristics:**

- Copy generation can lead to performance drawbacks compared to mutable state.
    
- Not natively enforced in JavaScript (only by discipline or tooling).
    
    ```
    @Injectable({ providedIn: 'root' })
    export class UserService {
      private users: User[] = [];
    
      addUser(user: User) {
        this.users = [...this.users, user]; // IMMUTABLE
      }
    
      getUsers() {
        return [...this.users]; // return copy to avoid external mutation
      }
    }
    ```
    

---

### Mutable

A state is mutable if values can be changed in place without creating a new reference.

```
@Injectable({ providedIn: 'root' })
export class UserService {
  private users: User[] = [];

  addUser(user: User) {
    this.users.push(user); // MUTABLE!
  }

  getUsers() {
    return this.users;
  }
}
```

### Learning:

- Immutability is important for Angular's change detection, especially when using ChangeDetectionStrategy.OnPush.
    
- Never expose internal state as a reference to the outside world.
    
    - Always return a copy or a readonly view (e.g., return [...this.users]).
        
- Primitive values (number, string, etc.) are safe to return, since they are immutable by nature.