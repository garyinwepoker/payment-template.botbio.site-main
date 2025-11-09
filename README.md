这是一个使用 [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app) 创建的 [Next.js](https://nextjs.org/) 项目。

## 开始使用

### 安装依赖
``` bash
npm install
```

### 环境变量配置

在项目根目录将`.env.example` 文件重命名为 `.env.local` 文件，添加以下环境变量：

```bash
# Supabase 配置
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# 应用基础配置
NEXT_PUBLIC_BASE_URL=http://localhost:3000

# Z-Pay 支付网关配置
ZPAY_PID=your_zpay_pid
ZPAY_KEY=your_zpay_key
```

### 在supabase中配置数据库
在Supabase的SQL Editor中输入下面的SQL，以创建数据库。
```sql
-- Create zpay_transactions table
CREATE TABLE IF NOT EXISTS "public"."zpay_transactions" (
  "id" uuid NOT NULL DEFAULT gen_random_uuid(),
  "created_at" timestamp with time zone NOT NULL DEFAULT now(),
  "updated_at" timestamp with time zone NOT NULL DEFAULT now(),
  "user_id" uuid NOT NULL REFERENCES auth.users(id),
  "product_id" text NOT NULL,
  "amount" decimal(10,2) NOT NULL,
  "currency" text NOT NULL DEFAULT 'CNY',
  "status" text NOT NULL DEFAULT 'pending',
  "out_trade_no" text NOT NULL UNIQUE,
  "trade_no" text,
  "payment_method" text NOT NULL,
  "notify_count" integer NOT NULL DEFAULT 0,
  "expires_at" timestamp with time zone,
  "subscription_start" timestamp with time zone,
  "subscription_end" timestamp with time zone,
  "is_subscription" boolean NOT NULL DEFAULT false,
  "metadata" jsonb,
  PRIMARY KEY ("id")
);

-- Add comment to table
COMMENT ON TABLE "public"."zpay_transactions" IS 'Stores all payment transactions information';

-- Create index for faster lookup
CREATE INDEX IF NOT EXISTS idx_zpay_transactions_user_id ON public.zpay_transactions (user_id);
CREATE INDEX IF NOT EXISTS idx_zpay_transactions_out_trade_no ON public.zpay_transactions (out_trade_no);
CREATE INDEX IF NOT EXISTS idx_zpay_transactions_status ON public.zpay_transactions (status);

-- Enable Row Level Security
ALTER TABLE "public"."zpay_transactions" ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "Users can view their own transactions" 
  ON "public"."zpay_transactions" 
  FOR SELECT 
  USING (auth.uid() = user_id);

-- Create function to auto-update updated_at
CREATE OR REPLACE FUNCTION public.update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create trigger to auto-update updated_at
CREATE TRIGGER update_zpay_transactions_updated_at
BEFORE UPDATE ON public.zpay_transactions
FOR EACH ROW
EXECUTE FUNCTION public.update_updated_at_column(); 
```


### 运行开发服务器

```bash
npm run dev
```


### 支付网关说明
- Z-Pay 支付平台域名：https://7-pay.cn/
- 请确保在正式环境中使用正确的支付网关配置
- 开发环境建议使用测试账号进行支付测试

## 订单和支付处理逻辑

### 购买历史查询
- 系统只查询当前登录用户的交易记录
- 成功支付的订单持久保存并显示
- 待支付订单只显示创建时间在10分钟内的记录
- 超过10分钟未支付的订单会自动在界面上隐藏（数据库中仍保留）

### 支付处理
- 点击支付历史中的"去支付"按钮会使用现有订单记录，不会创建新订单
- 支付系统会使用参数`useExistingTransaction: true`标记使用已有订单
- 订单数据包含用户ID(`user_id`)用于关联用户和交易记录
- 支付完成后，后端会自动更新订单状态为"success"
- 目前网站模板默认使用的微信支付，如果想使用支付宝支付，全局搜索`wxpay`，提供成为`alipay`
