```
edit
/vendor/laravel/ui/auth-backend/AuthenticatesUsers.php
```

```
    protected function credentials(Request $request)
    {
        // return $request->only($this->username(), 'password');

        return $request->only($this->username(), 'password') + ['status' => 'active'];
    }
```