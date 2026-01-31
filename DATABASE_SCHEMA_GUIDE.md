# Database Schema Design Guide
## Enterprise-Grade Database Architecture & Best Practices

---

## Table of Contents
1. [Database Design Principles](#database-design-principles)
2. [Schema Structure Strategy](#schema-structure-strategy)
3. [Core Entity Design](#core-entity-design)
4. [Relationship Patterns](#relationship-patterns)
5. [Indexing Strategy](#indexing-strategy)
6. [Data Types & Constraints](#data-types--constraints)
7. [Security & Access Control](#security--access-control)
8. [Performance Optimization](#performance-optimization)
9. [Migration Strategy](#migration-strategy)
10. [Best Practices & Guidelines](#best-practices--guidelines)

---

## 1. Database Design Principles

### ACID Compliance
- **Atomicity**: All operations in a transaction succeed or fail together
- **Consistency**: Database remains in valid state after transactions
- **Isolation**: Concurrent transactions don't interfere with each other
- **Durability**: Committed transactions persist even after system failure

### Normalization Strategy
```sql
-- 1NF: Atomic values, unique rows
-- 2NF: No partial dependencies on composite keys
-- 3NF: No transitive dependencies
-- BCNF: Every determinant is a candidate key

-- Example: Properly normalized user and address tables
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE addresses (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    type VARCHAR(20) CHECK (type IN ('home', 'work', 'billing', 'shipping')),
    street_address VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(50),
    postal_code VARCHAR(20),
    country VARCHAR(2) NOT NULL DEFAULT 'US',
    is_primary BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Denormalization When Appropriate
```sql
-- Strategic denormalization for performance
CREATE TABLE user_profiles (
    user_id INTEGER PRIMARY KEY REFERENCES users(id),
    full_name VARCHAR(201) GENERATED ALWAYS AS (first_name || ' ' || last_name) STORED,
    total_orders INTEGER DEFAULT 0,
    total_spent DECIMAL(10,2) DEFAULT 0.00,
    last_order_date TIMESTAMP WITH TIME ZONE,
    -- Denormalized for quick access
    primary_address_line VARCHAR(255),
    primary_city VARCHAR(100),
    primary_country VARCHAR(2)
);
```

---

## 2. Schema Structure Strategy

### Multi-Schema Organization
```sql
-- Separate schemas for different domains
CREATE SCHEMA auth;      -- Authentication & authorization
CREATE SCHEMA core;      -- Core business entities
CREATE SCHEMA analytics; -- Analytics and reporting
CREATE SCHEMA audit;     -- Audit trails
CREATE SCHEMA config;    -- Configuration data

-- Example usage
CREATE TABLE auth.users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE core.products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Naming Conventions
```sql
-- Table names: plural, snake_case
CREATE TABLE user_accounts;
CREATE TABLE order_items;
CREATE TABLE product_categories;

-- Column names: snake_case, descriptive
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    order_number VARCHAR(50) UNIQUE NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    order_status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Index names: descriptive with prefix
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status_created ON orders(order_status, created_at);
CREATE UNIQUE INDEX uniq_orders_number ON orders(order_number);

-- Foreign key names: descriptive
ALTER TABLE orders ADD CONSTRAINT fk_orders_user_id 
    FOREIGN KEY (user_id) REFERENCES users(id);
```

---

## 3. Core Entity Design

### User Management System
```sql
-- Users table with essential fields
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(20),
    date_of_birth DATE,
    is_active BOOLEAN DEFAULT TRUE,
    is_verified BOOLEAN DEFAULT FALSE,
    last_login_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_email_format CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
    CONSTRAINT chk_username_length CHECK (length(username) >= 3),
    CONSTRAINT chk_phone_format CHECK (phone ~* '^\+?[1-9]\d{1,14}$')
);

-- User roles and permissions
CREATE TABLE roles (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE permissions (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL,
    resource VARCHAR(50) NOT NULL,
    action VARCHAR(50) NOT NULL,
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE role_permissions (
    role_id INTEGER REFERENCES roles(id) ON DELETE CASCADE,
    permission_id INTEGER REFERENCES permissions(id) ON DELETE CASCADE,
    granted_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    granted_by INTEGER REFERENCES users(id),
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_roles (
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    role_id INTEGER REFERENCES roles(id) ON DELETE CASCADE,
    assigned_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    assigned_by INTEGER REFERENCES users(id),
    expires_at TIMESTAMP WITH TIME ZONE,
    PRIMARY KEY (user_id, role_id)
);
```

### Product Catalog System
```sql
-- Categories with hierarchical structure
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    parent_id INTEGER REFERENCES categories(id),
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Products with comprehensive attributes
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    short_description VARCHAR(500),
    sku VARCHAR(100) UNIQUE NOT NULL,
    barcode VARCHAR(50),
    price DECIMAL(10,2) NOT NULL,
    cost_price DECIMAL(10,2),
    compare_at_price DECIMAL(10,2),
    weight DECIMAL(8,3),
    dimensions JSONB, -- {length, width, height, unit}
    inventory_quantity INTEGER DEFAULT 0,
    track_inventory BOOLEAN DEFAULT TRUE,
    allow_backorder BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    is_featured BOOLEAN DEFAULT FALSE,
    meta_title VARCHAR(255),
    meta_description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_price_positive CHECK (price >= 0),
    CONSTRAINT chk_inventory_non_negative CHECK (inventory_quantity >= 0),
    CONSTRAINT chk_weight_positive CHECK (weight IS NULL OR weight > 0)
);

-- Product categories relationship
CREATE TABLE product_categories (
    product_id INTEGER REFERENCES products(id) ON DELETE CASCADE,
    category_id INTEGER REFERENCES categories(id) ON DELETE CASCADE,
    is_primary BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    PRIMARY KEY (product_id, category_id)
);

-- Product variants for different options
CREATE TABLE product_variants (
    id SERIAL PRIMARY KEY,
    product_id INTEGER REFERENCES products(id) ON DELETE CASCADE,
    sku VARCHAR(100) UNIQUE NOT NULL,
    title VARCHAR(255) NOT NULL,
    price DECIMAL(10,2),
    compare_at_price DECIMAL(10,2),
    inventory_quantity INTEGER DEFAULT 0,
    weight DECIMAL(8,3),
    option1 VARCHAR(100), -- e.g., Size
    option2 VARCHAR(100), -- e.g., Color
    option3 VARCHAR(100), -- e.g., Material
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Order Management System
```sql
-- Orders with comprehensive tracking
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    order_number VARCHAR(50) UNIQUE NOT NULL,
    user_id INTEGER REFERENCES users(id),
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    
    -- Financial information
    subtotal DECIMAL(10,2) NOT NULL DEFAULT 0,
    tax_amount DECIMAL(10,2) NOT NULL DEFAULT 0,
    shipping_amount DECIMAL(10,2) NOT NULL DEFAULT 0,
    discount_amount DECIMAL(10,2) NOT NULL DEFAULT 0,
    total_amount DECIMAL(10,2) NOT NULL,
    
    -- Status tracking
    order_status VARCHAR(20) NOT NULL DEFAULT 'pending',
    payment_status VARCHAR(20) NOT NULL DEFAULT 'pending',
    fulfillment_status VARCHAR(20) NOT NULL DEFAULT 'unfulfilled',
    
    -- Addresses (denormalized for historical accuracy)
    billing_address JSONB NOT NULL,
    shipping_address JSONB NOT NULL,
    
    -- Timestamps
    placed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    shipped_at TIMESTAMP WITH TIME ZONE,
    delivered_at TIMESTAMP WITH TIME ZONE,
    cancelled_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_order_status CHECK (order_status IN ('pending', 'confirmed', 'processing', 'shipped', 'delivered', 'cancelled', 'refunded')),
    CONSTRAINT chk_payment_status CHECK (payment_status IN ('pending', 'paid', 'partially_paid', 'refunded', 'failed')),
    CONSTRAINT chk_fulfillment_status CHECK (fulfillment_status IN ('unfulfilled', 'partial', 'fulfilled')),
    CONSTRAINT chk_total_positive CHECK (total_amount >= 0)
);

-- Order items with detailed tracking
CREATE TABLE order_items (
    id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES orders(id) ON DELETE CASCADE,
    product_id INTEGER REFERENCES products(id),
    product_variant_id INTEGER REFERENCES product_variants(id),
    
    -- Product snapshot (for historical accuracy)
    product_name VARCHAR(255) NOT NULL,
    product_sku VARCHAR(100) NOT NULL,
    variant_title VARCHAR(255),
    
    -- Pricing and quantity
    quantity INTEGER NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    total_price DECIMAL(10,2) NOT NULL,
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT chk_quantity_positive CHECK (quantity > 0),
    CONSTRAINT chk_unit_price_non_negative CHECK (unit_price >= 0),
    CONSTRAINT chk_total_price_calculation CHECK (total_price = quantity * unit_price)
);
```

---

## 4. Relationship Patterns

### One-to-Many Relationships
```sql
-- User has many orders
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    -- other fields...
);

-- Category has many products (through junction table)
CREATE TABLE product_categories (
    product_id INTEGER REFERENCES products(id) ON DELETE CASCADE,
    category_id INTEGER REFERENCES categories(id) ON DELETE CASCADE,
    PRIMARY KEY (product_id, category_id)
);
```

### Many-to-Many Relationships
```sql
-- Users can have multiple roles, roles can have multiple users
CREATE TABLE user_roles (
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    role_id INTEGER REFERENCES roles(id) ON DELETE CASCADE,
    assigned_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    assigned_by INTEGER REFERENCES users(id),
    expires_at TIMESTAMP WITH TIME ZONE,
    PRIMARY KEY (user_id, role_id)
);

-- Products can have multiple tags, tags can be on multiple products
CREATE TABLE product_tags (
    product_id INTEGER REFERENCES products(id) ON DELETE CASCADE,
    tag_id INTEGER REFERENCES tags(id) ON DELETE CASCADE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    PRIMARY KEY (product_id, tag_id)
);
```

### Self-Referencing Relationships
```sql
-- Categories with parent-child hierarchy
CREATE TABLE categories (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    parent_id INTEGER REFERENCES categories(id) ON DELETE SET NULL,
    level INTEGER DEFAULT 0,
    path VARCHAR(500), -- Materialized path: /1/5/12/
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Users with referral system
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    referred_by INTEGER REFERENCES users(id) ON DELETE SET NULL,
    referral_code VARCHAR(20) UNIQUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## 5. Indexing Strategy

### Primary and Unique Indexes
```sql
-- Primary keys (automatically indexed)
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid()
);

-- Unique constraints for business logic
CREATE UNIQUE INDEX uniq_users_email ON users(email);
CREATE UNIQUE INDEX uniq_users_username ON users(username) WHERE username IS NOT NULL;
```

### Performance Indexes
```sql
-- Single column indexes for frequent queries
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(order_status);
CREATE INDEX idx_products_active ON products(is_active) WHERE is_active = TRUE;

-- Composite indexes for complex queries
CREATE INDEX idx_orders_user_status_date ON orders(user_id, order_status, created_at);
CREATE INDEX idx_products_category_active ON products(category_id, is_active, created_at);

-- Partial indexes for specific conditions
CREATE INDEX idx_orders_pending ON orders(created_at) WHERE order_status = 'pending';
CREATE INDEX idx_users_unverified ON users(created_at) WHERE is_verified = FALSE;

-- Text search indexes
CREATE INDEX idx_products_search ON products USING gin(to_tsvector('english', name || ' ' || COALESCE(description, '')));

-- JSON indexes for JSONB columns
CREATE INDEX idx_products_dimensions ON products USING gin(dimensions);
CREATE INDEX idx_orders_billing_address ON orders USING gin(billing_address);
```

### Index Maintenance
```sql
-- Monitor index usage
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- Find unused indexes
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
AND indexname NOT LIKE '%_pkey';
```

---

## 6. Data Types & Constraints

### Appropriate Data Types
```sql
CREATE TABLE comprehensive_example (
    -- Numeric types
    id SERIAL PRIMARY KEY,
    big_id BIGSERIAL,
    price DECIMAL(10,2),        -- Exact decimal for money
    percentage DECIMAL(5,2),    -- 0.00 to 999.99
    rating REAL,                -- Floating point for ratings
    
    -- String types
    email VARCHAR(255),         -- Variable length with limit
    description TEXT,           -- Unlimited text
    status CHAR(1),            -- Fixed length for codes
    
    -- Date/Time types
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    birth_date DATE,
    event_time TIME,
    
    -- Boolean
    is_active BOOLEAN DEFAULT TRUE,
    
    -- JSON
    metadata JSONB,            -- Binary JSON for better performance
    settings JSON,             -- Regular JSON
    
    -- Arrays
    tags TEXT[],
    scores INTEGER[],
    
    -- UUID
    uuid UUID DEFAULT gen_random_uuid(),
    
    -- Network types
    ip_address INET,
    mac_address MACADDR
);
```

### Comprehensive Constraints
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    username VARCHAR(50),
    age INTEGER,
    salary DECIMAL(10,2),
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Check constraints
    CONSTRAINT chk_email_format 
        CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
    CONSTRAINT chk_username_length 
        CHECK (username IS NULL OR length(username) >= 3),
    CONSTRAINT chk_age_range 
        CHECK (age IS NULL OR (age >= 13 AND age <= 120)),
    CONSTRAINT chk_salary_positive 
        CHECK (salary IS NULL OR salary >= 0),
    CONSTRAINT chk_status_valid 
        CHECK (status IN ('active', 'inactive', 'suspended', 'deleted')),
    
    -- Unique constraints
    CONSTRAINT uniq_email UNIQUE (email),
    CONSTRAINT uniq_username UNIQUE (username)
);

-- Exclusion constraints for overlapping ranges
CREATE TABLE bookings (
    id SERIAL PRIMARY KEY,
    room_id INTEGER NOT NULL,
    start_time TIMESTAMP WITH TIME ZONE NOT NULL,
    end_time TIMESTAMP WITH TIME ZONE NOT NULL,
    
    CONSTRAINT chk_booking_times CHECK (start_time < end_time),
    EXCLUDE USING gist (
        room_id WITH =,
        tstzrange(start_time, end_time) WITH &&
    )
);
```

---

## 7. Security & Access Control

### Row Level Security (RLS)
```sql
-- Enable RLS on sensitive tables
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

-- Users can only see their own data
CREATE POLICY user_own_data ON users
    FOR ALL TO authenticated_users
    USING (id = current_user_id());

-- Admins can see all data
CREATE POLICY admin_all_data ON users
    FOR ALL TO admin_users
    USING (true);

-- Orders policy - users see own orders, admins see all
CREATE POLICY user_own_orders ON orders
    FOR ALL TO authenticated_users
    USING (user_id = current_user_id());

CREATE POLICY admin_all_orders ON orders
    FOR ALL TO admin_users
    USING (true);
```

### Database Roles and Permissions
```sql
-- Create application roles
CREATE ROLE app_read;
CREATE ROLE app_write;
CREATE ROLE app_admin;

-- Grant permissions to roles
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_read;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO app_write;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO app_admin;

-- Grant sequence permissions
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO app_write;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO app_admin;

-- Create application users
CREATE USER app_readonly WITH PASSWORD 'secure_password';
CREATE USER app_readwrite WITH PASSWORD 'secure_password';
CREATE USER app_administrator WITH PASSWORD 'secure_password';

-- Assign roles to users
GRANT app_read TO app_readonly;
GRANT app_write TO app_readwrite;
GRANT app_admin TO app_administrator;
```

### Data Encryption
```sql
-- Encrypt sensitive columns
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE sensitive_data (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    ssn_encrypted BYTEA, -- Encrypted SSN
    credit_card_encrypted BYTEA, -- Encrypted credit card
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Functions for encryption/decryption
CREATE OR REPLACE FUNCTION encrypt_sensitive(data TEXT, key TEXT)
RETURNS BYTEA AS $$
BEGIN
    RETURN pgp_sym_encrypt(data, key);
END;
$$ LANGUAGE plpgsql;

CREATE OR REPLACE FUNCTION decrypt_sensitive(encrypted_data BYTEA, key TEXT)
RETURNS TEXT AS $$
BEGIN
    RETURN pgp_sym_decrypt(encrypted_data, key);
END;
$$ LANGUAGE plpgsql;
```

---

## 8. Performance Optimization

### Query Optimization Patterns
```sql
-- Use EXPLAIN ANALYZE to understand query performance
EXPLAIN ANALYZE
SELECT u.email, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.created_at >= '2023-01-01'
GROUP BY u.id, u.email
HAVING COUNT(o.id) > 5;

-- Optimize with proper indexes
CREATE INDEX idx_users_created_at ON users(created_at);
CREATE INDEX idx_orders_user_id_created ON orders(user_id, created_at);

-- Use window functions for complex analytics
SELECT 
    user_id,
    order_date,
    total_amount,
    SUM(total_amount) OVER (
        PARTITION BY user_id 
        ORDER BY order_date 
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) as running_total
FROM orders
ORDER BY user_id, order_date;
```

### Partitioning Strategy
```sql
-- Partition large tables by date
CREATE TABLE orders_partitioned (
    id SERIAL,
    user_id INTEGER NOT NULL,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10,2),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
) PARTITION BY RANGE (order_date);

-- Create monthly partitions
CREATE TABLE orders_2023_01 PARTITION OF orders_partitioned
    FOR VALUES FROM ('2023-01-01') TO ('2023-02-01');

CREATE TABLE orders_2023_02 PARTITION OF orders_partitioned
    FOR VALUES FROM ('2023-02-01') TO ('2023-03-01');

-- Automatic partition creation function
CREATE OR REPLACE FUNCTION create_monthly_partition(table_name TEXT, start_date DATE)
RETURNS VOID AS $$
DECLARE
    partition_name TEXT;
    end_date DATE;
BEGIN
    partition_name := table_name || '_' || to_char(start_date, 'YYYY_MM');
    end_date := start_date + INTERVAL '1 month';
    
    EXECUTE format('CREATE TABLE %I PARTITION OF %I FOR VALUES FROM (%L) TO (%L)',
                   partition_name, table_name, start_date, end_date);
END;
$$ LANGUAGE plpgsql;
```

### Materialized Views for Analytics
```sql
-- Create materialized view for expensive aggregations
CREATE MATERIALIZED VIEW user_order_summary AS
SELECT 
    u.id as user_id,
    u.email,
    COUNT(o.id) as total_orders,
    SUM(o.total_amount) as total_spent,
    AVG(o.total_amount) as avg_order_value,
    MAX(o.created_at) as last_order_date,
    MIN(o.created_at) as first_order_date
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.email;

-- Create index on materialized view
CREATE INDEX idx_user_order_summary_total_spent ON user_order_summary(total_spent DESC);

-- Refresh strategy
CREATE OR REPLACE FUNCTION refresh_user_order_summary()
RETURNS VOID AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY user_order_summary;
END;
$$ LANGUAGE plpgsql;

-- Schedule refresh (using pg_cron extension)
SELECT cron.schedule('refresh-user-summary', '0 2 * * *', 'SELECT refresh_user_order_summary();');
```

---

## 9. Migration Strategy

### Version Control for Database
```sql
-- migrations/001_initial_schema.sql
-- Create initial tables
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- migrations/002_add_user_profiles.sql
-- Add user profiles table
CREATE TABLE user_profiles (
    user_id INTEGER PRIMARY KEY REFERENCES users(id),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- migrations/003_add_orders.sql
-- Add orders functionality
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    total_amount DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Safe Migration Practices
```sql
-- Add columns with defaults (safe)
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
ALTER TABLE users ADD COLUMN is_verified BOOLEAN DEFAULT FALSE;

-- Add indexes concurrently (safe for production)
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);

-- Rename columns safely
ALTER TABLE users RENAME COLUMN phone TO phone_number;

-- Drop columns safely (after ensuring no dependencies)
-- Step 1: Remove from application code
-- Step 2: Wait for deployment
-- Step 3: Drop column
ALTER TABLE users DROP COLUMN old_column;

-- Change column types safely
-- Step 1: Add new column
ALTER TABLE users ADD COLUMN new_phone VARCHAR(20);

-- Step 2: Populate new column
UPDATE users SET new_phone = old_phone::VARCHAR;

-- Step 3: Update application to use new column
-- Step 4: Drop old column
ALTER TABLE users DROP COLUMN old_phone;

-- Step 5: Rename new column
ALTER TABLE users RENAME COLUMN new_phone TO phone;
```

### Rollback Strategy
```sql
-- Always include rollback scripts
-- rollback/003_remove_orders.sql
DROP TABLE IF EXISTS orders;

-- rollback/002_remove_user_profiles.sql
DROP TABLE IF EXISTS user_profiles;

-- rollback/001_remove_initial_schema.sql
DROP TABLE IF EXISTS users;

-- Use transactions for complex migrations
BEGIN;

-- Migration steps here
ALTER TABLE users ADD COLUMN new_field VARCHAR(100);
UPDATE users SET new_field = 'default_value';
ALTER TABLE users ALTER COLUMN new_field SET NOT NULL;

-- Verify migration
DO $$
BEGIN
    IF NOT EXISTS (
        SELECT 1 FROM information_schema.columns 
        WHERE table_name = 'users' AND column_name = 'new_field'
    ) THEN
        RAISE EXCEPTION 'Migration failed: new_field column not created';
    END IF;
END $$;

COMMIT;
```

---

## 10. Best Practices & Guidelines

### Do's and Don'ts

#### Database Design Do's:
- ✅ Use meaningful, consistent naming conventions
- ✅ Implement proper foreign key constraints
- ✅ Add appropriate indexes for query performance
- ✅ Use appropriate data types for each column
- ✅ Implement data validation at database level
- ✅ Use transactions for data consistency
- ✅ Plan for scalability from the beginning
- ✅ Document your schema and relationships

#### Database Design Don'ts:
- ❌ Don't store calculated values unless necessary
- ❌ Don't use generic column names (data1, data2)
- ❌ Don't ignore normalization principles
- ❌ Don't create indexes without understanding query patterns
- ❌ Don't store sensitive data in plain text
- ❌ Don't use SELECT * in production queries
- ❌ Don't ignore database constraints
- ❌ Don't skip backup and recovery planning

### Performance Guidelines
```sql
-- Good: Specific columns, proper WHERE clause
SELECT id, email, created_at 
FROM users 
WHERE is_active = TRUE 
AND created_at >= '2023-01-01'
ORDER BY created_at DESC 
LIMIT 100;

-- Bad: SELECT *, no WHERE clause
SELECT * FROM users ORDER BY created_at DESC;

-- Good: Use EXISTS for checking existence
SELECT u.email 
FROM users u 
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.user_id = u.id
);

-- Bad: Use COUNT for checking existence
SELECT u.email 
FROM users u 
WHERE (
    SELECT COUNT(*) FROM orders o WHERE o.user_id = u.id
) > 0;
```

### Security Guidelines
```sql
-- Always use parameterized queries (in application code)
-- Good: $1, $2 are parameters
SELECT * FROM users WHERE email = $1 AND password_hash = $2;

-- Bad: String concatenation (SQL injection risk)
-- SELECT * FROM users WHERE email = '" + email + "' AND password = '" + password + "'

-- Use database functions for sensitive operations
CREATE OR REPLACE FUNCTION authenticate_user(p_email TEXT, p_password TEXT)
RETURNS TABLE(user_id INTEGER, is_valid BOOLEAN) AS $$
BEGIN
    RETURN QUERY
    SELECT u.id, (u.password_hash = crypt(p_password, u.password_hash))
    FROM users u
    WHERE u.email = p_email AND u.is_active = TRUE;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### Monitoring and Maintenance
```sql
-- Monitor table sizes
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables 
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- Monitor slow queries
SELECT 
    query,
    calls,
    total_time,
    mean_time,
    rows
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- Regular maintenance tasks
-- Analyze tables for query planner
ANALYZE;

-- Update statistics
UPDATE pg_stat_user_tables SET n_tup_ins = 0, n_tup_upd = 0, n_tup_del = 0;

-- Vacuum tables to reclaim space
VACUUM ANALYZE;
```

### Backup and Recovery Strategy
```sql
-- Create backup script
#!/bin/bash
DB_NAME="myapp"
BACKUP_DIR="/backups"
DATE=$(date +%Y%m%d_%H%M%S)

# Full backup
pg_dump -h localhost -U postgres -d $DB_NAME > $BACKUP_DIR/full_backup_$DATE.sql

# Schema only backup
pg_dump -h localhost -U postgres -d $DB_NAME --schema-only > $BACKUP_DIR/schema_backup_$DATE.sql

# Data only backup
pg_dump -h localhost -U postgres -d $DB_NAME --data-only > $BACKUP_DIR/data_backup_$DATE.sql

# Compressed backup
pg_dump -h localhost -U postgres -d $DB_NAME | gzip > $BACKUP_DIR/compressed_backup_$DATE.sql.gz

# Point-in-time recovery setup
# Enable WAL archiving in postgresql.conf:
# wal_level = replica
# archive_mode = on
# archive_command = 'cp %p /archive/%f'
```

---

## Conclusion

This database schema guide provides a comprehensive foundation for building robust, scalable, and maintainable database systems. Key takeaways:

1. **Plan for Scale**: Design with future growth in mind
2. **Security First**: Implement security at the database level
3. **Performance Matters**: Index strategically and monitor query performance
4. **Consistency is Key**: Use consistent naming and design patterns
5. **Document Everything**: Maintain clear documentation of schema and relationships
6. **Test Migrations**: Always test schema changes in staging environments
7. **Monitor Continuously**: Regular monitoring prevents performance issues

Remember: Good database design is an investment in your application's future success and maintainability.