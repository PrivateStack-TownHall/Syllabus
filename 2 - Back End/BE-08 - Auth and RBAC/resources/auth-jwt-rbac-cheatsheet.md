# Cheatsheet — Authentication (bcrypt + JWT), RBAC & Anti-IDOR

## 1. Instalasi & Variabel Lingkungan

```bash
npm install bcrypt jsonwebtoken
```

```env
JWT_SECRET=gunakan_string_acak_minimal_32_karakter_jangan_commit_ke_git
JWT_EXPIRES_IN=1d
BCRYPT_ROUNDS=10
```

---

## 2. Menyembunyikan Password Secara Otomatis di Model Sequelize

```js
User.init(
  {
    name: { type: DataTypes.STRING, allowNull: false },
    email: { type: DataTypes.STRING, allowNull: false, unique: true },
    password: { type: DataTypes.STRING, allowNull: false },
    role: { type: DataTypes.ENUM("admin", "member"), defaultValue: "member" },
  },
  {
    sequelize,
    modelName: "User",
    defaultScope: {
      attributes: { exclude: ["password"] }, // Aman di semua findAll / findByPk
    },
    scopes: {
      withPassword: { attributes: {} },      // Dipakai khusus saat login / change-password
    },
  },
);
```

---

## 3. Operasi `bcrypt` & `jsonwebtoken`

```js
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");

// Hash saat register
const passwordHash = await bcrypt.hash(plainPassword, Number(process.env.BCRYPT_ROUNDS) || 10);

// Verifikasi saat login
const user = await User.scope("withPassword").findOne({ where: { email } });
const isMatch = user ? await bcrypt.compare(plainPassword, user.password) : false;

// Terbitkan token
const accessToken = jwt.sign(
  { id: user.id, email: user.email, role: user.role },
  process.env.JWT_SECRET,
  { expiresIn: process.env.JWT_EXPIRES_IN || "1d" },
);

// Verifikasi token
const decoded = jwt.verify(accessToken, process.env.JWT_SECRET);
```

---

## 4. Middleware `authenticate` & `authorize`

```js
exports.authenticate = async (req, _res, next) => {
  try {
    const authHeader = req.headers.authorization;
    if (!authHeader?.startsWith("Bearer ")) {
      throw new AppError("Authentication required", 401);
    }
    const decoded = jwt.verify(authHeader.slice(7).trim(), process.env.JWT_SECRET);
    const user = await User.findByPk(decoded.id);
    if (!user) throw new AppError("User no longer exists", 401);

    req.user = user;
    next();
  } catch (err) {
    next(err instanceof AppError ? err : new AppError("Invalid or expired token", 401));
  }
};

exports.authorize = (...roles) => (req, _res, next) => {
  if (!req.user) return next(new AppError("Authentication required", 401));
  if (!roles.includes(req.user.role)) {
    return next(new AppError("Forbidden: insufficient permissions", 403));
  }
  next();
};
```

---

## 5. Pola Ownership Check (Proteksi IDOR)

```js
function assertOwnerOrAdmin(resourceOwnerId, currentUser) {
  const isOwner = Number(resourceOwnerId) === Number(currentUser.id);
  const isAdmin = currentUser.role === "admin";
  if (!isOwner && !isAdmin) {
    throw new AppError("You do not have permission to access this resource", 403);
  }
}
```

---

## 6. Checklist Keamanan Auth REST API

- [ ] Registrasi publik mengabaikan `req.body.role` (mencegah *Privilege Escalation*)
- [ ] Email selalu dinormalisasi (`email.trim().toLowerCase()`) saat register maupun login
- [ ] Pesan gagal login tidak membocorkan apakah email terdaftar atau tidak
- [ ] `userId` pada pembuatan transaksi/data diambil dari `req.user.id`, bukan `req.body.userId`
