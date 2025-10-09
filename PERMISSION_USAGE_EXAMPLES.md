# PERMISSION USAGE EXAMPLES

## 📋 HỆ THỐNG PHÂN QUYỀN ĐÃ TRIỂN KHAI THÀNH CÔNG

### ✅ Database Structure:
- **tp_roles**: Bảng vai trò (admin, manager, staff)
- **tp_permissions**: Bảng quyền (category.view, product.create, etc.)
- **tp_role_permission**: Bảng trung gian role-permission
- **tp_role_user**: Bảng trung gian user-role

### ✅ Models & Traits:
- **Role**: Model với methods givePermissionTo(), syncPermissions()
- **Permission**: Model với getByGroup(), scopeOfGroup()
- **HasRoles**: Trait cho User với đầy đủ methods
- **User**: Đã integrate HasRoles trait

### ✅ Middleware:
- **CheckRole**: Kiểm tra vai trò user
- **CheckPermission**: Kiểm tra quyền cụ thể

### ✅ Blade Directives:
- **@hasRole('admin')**: Kiểm tra role
- **@hasPermission('product.create')**: Kiểm tra permission
- **@hasAnyRole('admin', 'manager')**: Kiểm tra nhiều roles
- **@hasAnyPermission('product.edit', 'product.delete')**: Kiểm tra nhiều permissions

---

## 🚀 EXAMPLES SỬ DỤNG

### 1. Trong Routes:

```php
// Routes với middleware role
Route::middleware(['auth', 'role:admin'])->group(function () {
    Route::get('/admin/dashboard', [AdminController::class, 'index']);
});

// Routes với middleware permission
Route::middleware(['auth', 'permission:category.create'])
    ->post('/categories', [CategoryController::class, 'store']);

// Multiple roles (OR logic)
Route::middleware(['auth', 'role:admin,manager'])
    ->get('/reports', [ReportController::class, 'index']);

// Multiple permissions (OR logic)
Route::middleware(['auth', 'permission:product.edit,product.delete'])
    ->put('/products/{id}', [ProductController::class, 'update']);

// Example cho Comment controller
Route::middleware(['auth', 'permission:comment.view'])
    ->get('/admin/comments', [CommentController::class, 'index']);
Route::middleware(['auth', 'permission:comment.delete'])
    ->delete('/admin/comments/{uuid}', [CommentController::class, 'destroy']);
```

### 2. Trong Controller:

```php
// Kiểm tra permission
if (!auth()->user()->hasPermission('product.delete')) {
    abort(403, 'Bạn không có quyền xóa sản phẩm');
}

// Kiểm tra role
if (auth()->user()->hasRole('admin')) {
    // Logic cho admin
}

// Kiểm tra nhiều permissions
if (auth()->user()->hasAllPermissions(['category.edit', 'category.delete'])) {
    // Logic khi có đủ quyền
}

// Example trong CommentController
public function index()
{
    if (!auth()->user()->hasPermission('comment.view')) {
        return redirect()->back()->with('error', 'Không có quyền xem bình luận');
    }
    // Logic hiển thị comments
}
```

### 3. Trong Blade Templates:

```blade
{{-- Kiểm tra role --}}
@hasRole('admin')
    <a href="/admin">Quản trị</a>
@endhasRole

{{-- Kiểm tra permission --}}
@hasPermission('category.create')
    <button class="btn btn-primary">Tạo danh mục</button>
@endhasPermission

{{-- Kiểm tra nhiều roles --}}
@hasAnyRole('admin', 'manager')
    <div class="admin-panel">
        Nội dung cho admin hoặc manager
    </div>
@endhasAnyRole

{{-- Kiểm tra nhiều permissions --}}
@hasAnyPermission('product.edit', 'product.delete')
    <div class="btn-group">
        <button class="btn btn-warning">Chỉnh sửa</button>
        <button class="btn btn-danger">Xóa</button>
    </div>
@endhasAnyPermission

{{-- Example cho Comment module --}}
@hasPermission('comment.view')
    <li><a href="{{ route('admin.comment.index') }}">Quản lý bình luận</a></li>
@endhasPermission

@hasPermission('comment.delete')
    <button onclick="deleteComment('{{ $comment->uuid }}')" class="btn btn-danger btn-sm">
        Xóa
    </button>
@endhasPermission
```

### 4. Gán Role/Permission:

```php
// Gán role cho user
$user = User::find(1);
$user->assignRole('manager');
$user->assignRole(['manager', 'staff']); // Multiple roles

// Gán permission cho role
$role = Role::where('name', 'manager')->first();
$role->givePermissionTo(1); // by ID
$role->givePermissionTo([1, 2, 3]); // multiple IDs
$role->givePermissionTo('category.create'); // by name

// Đồng bộ permissions (thay thế toàn bộ)
$role->syncPermissions([1, 2, 3, 4]);

// Thu hồi role
$user->removeRole('staff');

// Thu hồi permission
$role->revokePermissionTo('category.delete');
```

---

## 🧪 TEST ACCOUNTS

Đã tạo sẵn các tài khoản test:

| Email | Password | Role | Permissions |
|-------|----------|------|-------------|
| admin@test.com | 123456 | admin | Tất cả permissions |
| manager@test.com | 123456 | manager | Category, Product, Order (limited), User (view only), News, Comment |
| staff@test.com | 123456 | staff | Category (view), Product (view/create/edit), Order (view/create), News (view/create), Comment (view) |
| multi@test.com | 123456 | manager + staff | Kết hợp permissions của cả 2 roles |

---

## 🔧 KIỂM TRA PERMISSIONS

### Kiểm tra permissions của user:
```php
$user = User::find(1);

// Lấy tất cả permissions
$permissions = $user->permissions_attribute;

// Kiểm tra có permission cụ thể
$hasPermission = $user->hasPermission('category.create');

// Kiểm tra có tất cả permissions
$hasAll = $user->hasAllPermissions(['category.create', 'category.edit']);

// Kiểm tra có ít nhất 1 permission
$hasAny = $user->hasAnyPermission(['category.create', 'product.view']);
```

### Kiểm tra roles của user:
```php
$user = User::find(1);

// Kiểm tra có role
$hasRole = $user->hasRole('admin');

// Kiểm tra có tất cả roles
$hasAllRoles = $user->hasAllRoles(['admin', 'manager']);

// Lấy tất cả roles
$roles = $user->roles;
```

---

## 📝 NOTES

1. **Cache**: Permissions được cache 24h để tối ưu performance
2. **Middleware Logic**: Sử dụng OR logic - chỉ cần 1 trong các permissions/roles là đủ
3. **Backward Compatibility**: Vẫn giữ được system level cũ (User->level)
4. **Flexible**: Có thể gán nhiều roles cho 1 user
5. **Hierarchical**: Permissions được nhóm theo module (category, product, user, etc.)

---

## 🎯 NEXT STEPS

1. **Apply vào Comment Controller**: Update routes với middleware permissions
2. **Update Menu**: Hiển thị menu items dựa vào permissions
3. **Apply vào các Controllers khác**: Category, Product, News, etc.
4. **UI Role Management**: Tạo giao diện quản lý roles và permissions
5. **Cache Optimization**: Implement cache invalidation events

---

## 🔗 INTEGRATION VỚI COMMENT SYSTEM

Để integrate với Comment system đã có:

```php
// Trong routes/admin/comment.php
Route::middleware(['auth', 'permission:comment.view'])->group(function () {
    Route::get('/', [CommentController::class, 'index'])->name('admin.comment.index');
    Route::get('/{uuid}', [CommentController::class, 'edit'])->name('admin.comment.edit');
});

Route::middleware(['auth', 'permission:comment.delete'])->group(function () {
    Route::delete('/{uuid}', [CommentController::class, 'destroy'])->name('admin.comment.destroy');
    Route::delete('/', [CommentController::class, 'destroyAll'])->name('admin.comment.destroyAll');
});

Route::middleware(['auth', 'permission:comment.moderate'])->group(function () {
    Route::patch('/{uuid}/status', [CommentController::class, 'status'])->name('admin.comment.status');
});
```

Hệ thống phân quyền đã sẵn sàng sử dụng! 🎉