## E-Commerce Development Roadmap
Your project at a glance
12
Development phases

MVP → Production
Development approach

Customer
Shopping application

Admin
Business management



## Technology stack
- Frontend: Next.js, TypeScript, React, Tailwind CSS, shadcn/ui
- Backend: Node.js, Express.js, REST API
- Database: MongoDB, Mongoose
- Authentication: Better Auth
- State management: Zustand
- Data fetching: TanStack Query
- Validation: Zod
- Image storage: Cloudinary
- Testing: Vitest, Playwright
- Deployment: Vercel and Node.js hosting

## Complete development sequence
1. Phase 01 — Project Foundation
   
   Project setup, folder structure, configuration, Git, database connection and API foundation.
2. Phase 02 — Authentication & Authorization
   
   Registration, login, Google authentication, sessions, profiles, roles and permissions.
3. Phase 03 — Admin Product Management
   
   Admin layout, categories, brands, product CRUD, images, variations and inventory basics.
4. Phase 04 — Customer Storefront
   
   Homepage, navigation, product catalog, search, filters, sorting and product details.
5. Phase 05 — Shopping Cart & Wishlist
   
   Cart operations, quantity management, price calculations and saved products.
6. Phase 06 — Customer Account
   
   Customer dashboard, profile, addresses, order history and account settings.
7. Phase 07 — Checkout & Order Management
   
   Shipping information, delivery methods, COD, order creation and order lifecycle.
8. Phase 08 — Payment Integration
   
   SSLCommerz, bKash or other supported gateways, verification, webhooks and refunds.
9. Phase 09 — Advanced Inventory & Shipping
   
   Stock movements, reservations, courier integrations and delivery tracking.
10. Phase 10 — Business Management
    
    Coupons, reviews, returns, notifications, customer support and content management.
11. Phase 11 — Admin Analytics & Reporting
    
    Revenue, sales, orders, customers, reports, permissions and audit logs.
12. Phase 12 — Testing & Production Deployment
    
    Security, performance, SEO, automated testing, backups, monitoring and deployment.

## Detailed task breakdown
Each checkbox below represents a task you can work on independently. Complete them in order within each module.
Phase 01 — Project Foundation
Essential · Start here
## 1.1 Project initialization
- [ ] Create the main project directory ecommerce-platform.
- [ ] Create the client directory.
- [ ] Create the server directory.
- [ ] Create the docs directory.
- [ ] Initialize Git.
- [ ] Create a GitHub repository.
- [ ] Create the initial README.md.
## 1.2 Frontend setup
- [ ] Initialize Next.js with TypeScript.
- [ ] Configure the src/ directory.
- [ ] Configure Tailwind CSS.
- [ ] Install and configure shadcn/ui.
- [ ] Install Lucide icons.
- [ ] Configure global CSS.
- [ ] Configure fonts.
- [ ] Create a root layout.
- [ ] Create a homepage placeholder.
- [ ] Configure environment variables.
- [ ] Run and verify the frontend.
## 1.3 Backend setup
- [ ] Initialize the Node.js project.
- [ ] Configure TypeScript.
- [ ] Install Express.js.
- [ ] Install CORS.
- [ ] Install dotenv.
- [ ] Configure the development server.
- [ ] Create the Express application.
- [ ] Create the main server entry point.
- [ ] Configure JSON middleware.
- [ ] Configure CORS.
- [ ] Create a health-check endpoint.
- [ ] Create a global error-handling middleware.
- [ ] Test the server using Postman.
## 1.4 Database setup
- [ ] Create a MongoDB Atlas account.
- [ ] Create a MongoDB cluster.
- [ ] Create the project database.
- [ ] Configure the database connection string.
- [ ] Connect MongoDB with Mongoose.
- [ ] Create a database connection file.
- [ ] Handle connection errors.
- [ ] Verify database connectivity.
## 1.5 Backend architecture
- [ ] Create config/.
- [ ] Create controllers/.
- [ ] Create middlewares/.
- [ ] Create models/.
- [ ] Create routes/.
- [ ] Create services/.
- [ ] Create validators/.
- [ ] Create utils/.
- [ ] Create types/.
- [ ] Configure API versioning with /api/v1.
## 1.6 Frontend architecture
- [ ] Create components/.
- [ ] Create features/.
- [ ] Create hooks/.
- [ ] Create lib/.
- [ ] Create services/.
- [ ] Create stores/.
- [ ] Create types/.
- [ ] Organize the App Router structure.
## 1.7 Common configurations
- [ ] Configure frontend API base URL.
- [ ] Create a reusable API client.
- [ ] Configure shared TypeScript types.
- [ ] Install Zod.
- [ ] Configure request validation.
- [ ] Configure TanStack Query.
- [ ] Configure Zustand.
- [ ] Create reusable response utilities.
- [ ] Create a consistent API error response format.
Phase completion: Frontend and backend run independently, communicate with each other, and connect to MongoDB.

Phase 02 — Authentication & Authorization
2.1 Authentication setup
- [ ] Install Better Auth.
- [ ] Configure the authentication server.
- [ ] Configure the MongoDB adapter.
- [ ] Configure authentication environment variables.
- [ ] Configure the frontend authentication client.
- [ ] Verify the authentication session.
2.2 Registration
- [ ] Create the sign-up page.
- [ ] Create the registration form.
- [ ] Add name field.
- [ ] Add email field.
- [ ] Add password field.
- [ ] Add confirm-password field.
- [ ] Add form validation.
- [ ] Implement registration.
- [ ] Handle duplicate email.
- [ ] Display success messages.
- [ ] Display error messages.
2.3 Login
- [ ] Create the sign-in page.
- [ ] Create the login form.
- [ ] Implement email/password login.
- [ ] Implement Google login.
- [ ] Add password visibility toggle.
- [ ] Handle incorrect credentials.
- [ ] Handle successful login.
- [ ] Redirect authenticated users.
- [ ] Implement logout.
2.4 Email verification and recovery
- [ ] Configure SMTP/email provider.
- [ ] Create email verification template.
- [ ] Implement verification email sending.
- [ ] Create verification page.
- [ ] Handle expired verification links.
- [ ] Create forgot-password page.
- [ ] Implement password reset email.
- [ ] Create reset-password page.
- [ ] Implement password update.
2.5 Session and authorization
- [ ] Implement current-user session retrieval.
- [ ] Create authentication middleware.
- [ ] Create customer authorization checks.
- [ ] Create admin authorization checks.
- [ ] Create super-admin authorization checks.
- [ ] Protect customer routes.
- [ ] Protect admin routes.
- [ ] Protect admin APIs.
- [ ] Handle expired sessions.
- [ ] Test unauthorized access.
2.6 Role management foundation
- [ ] Define Guest role.
- [ ] Define Customer role.
- [ ] Define Admin role.
- [ ] Define Super Admin role.
- [ ] Define role permissions.
- [ ] Create role-management models if needed.
- [ ] Implement server-side role checks.
Phase completion: Registration, login, logout, session management and role-based access work correctly.

Phase 03 — Admin Product Management
Essential · Build before product browsing
First, build the admin's ability to add products. This gives your storefront real database data to display.
3.1 Admin dashboard foundation
- [ ] Create /admin route.
- [ ] Create admin layout.
- [ ] Create admin sidebar.
- [ ] Create admin header.
- [ ] Add admin logo.
- [ ] Add sidebar navigation.
- [ ] Add active navigation states.
- [ ] Add responsive sidebar.
- [ ] Protect admin layout.
- [ ] Create admin dashboard placeholder.
3.2 Category management
- [ ] Create Category model.
- [ ] Define category fields.
- [ ] Create category API routes.
- [ ] Implement create category API.
- [ ] Implement get all categories API.
- [ ] Implement get single category API.
- [ ] Implement update category API.
- [ ] Implement delete/archive category API.
- [ ] Create category management page.
- [ ] Create category table.
- [ ] Create category form.
- [ ] Add category image upload.
- [ ] Add category description.
- [ ] Implement category editing.
- [ ] Implement category deletion.
- [ ] Implement category activation/deactivation.
- [ ] Implement category ordering.
- [ ] Add subcategory support.
- [ ] Test category CRUD.
3.3 Brand management
- [ ] Create Brand model.
- [ ] Define brand fields.
- [ ] Create brand API routes.
- [ ] Implement create brand API.
- [ ] Implement get brands API.
- [ ] Implement update brand API.
- [ ] Implement delete/archive brand API.
- [ ] Create brand management page.
- [ ] Create brand table.
- [ ] Create brand form.
- [ ] Add brand logo upload.
- [ ] Implement brand editing.
- [ ] Implement brand deletion.
- [ ] Test brand CRUD.
3.4 Product management
- [ ] Design Product schema.
- [ ] Define product name.
- [ ] Define product slug.
- [ ] Define unique SKU.
- [ ] Define description.
- [ ] Define short description.
- [ ] Define category reference.
- [ ] Define brand reference.
- [ ] Define regular price.
- [ ] Define selling price.
- [ ] Define discount information.
- [ ] Define stock information.
- [ ] Define product status.
- [ ] Define featured status.
- [ ] Define product specifications.
- [ ] Define timestamps.
- [ ] Create Product model.
3.5 Product APIs
- [ ] Create product routes.
- [ ] Implement create product API.
- [ ] Implement get all products API.
- [ ] Implement get single product API.
- [ ] Implement update product API.
- [ ] Implement archive/delete product API.
- [ ] Implement publish/unpublish API.
- [ ] Implement featured product API.
- [ ] Implement best-selling product API.
- [ ] Implement new-arrival product API.
- [ ] Implement product pagination.
- [ ] Implement server-side validation.
- [ ] Test all product APIs.
3.6 Product image management
- [ ] Configure Cloudinary.
- [ ] Configure image upload middleware.
- [ ] Validate image file types.
- [ ] Validate image file sizes.
- [ ] Implement single image upload.
- [ ] Implement multiple image uploads.
- [ ] Implement product image gallery.
- [ ] Implement image deletion.
- [ ] Implement primary image selection.
- [ ] Test image upload and storage.
3.7 Product variations
- [ ] Design ProductVariant schema.
- [ ] Define variant attributes.
- [ ] Add color variations.
- [ ] Add size variations.
- [ ] Add separate SKU for variants.
- [ ] Add separate stock for variants.
- [ ] Add variant pricing where applicable.
- [ ] Implement variant creation.
- [ ] Implement variant editing.
- [ ] Implement variant deletion.
- [ ] Test variant management.
3.8 Product management UI
- [ ] Create products management page.
- [ ] Create products table.
- [ ] Add product search.
- [ ] Add product status filters.
- [ ] Add category filters.
- [ ] Add pagination.
- [ ] Create add-product page.
- [ ] Create product form.
- [ ] Implement product image preview.
- [ ] Implement product editing.
- [ ] Implement product archiving.
- [ ] Implement publish/unpublish controls.
- [ ] Implement featured product toggle.
- [ ] Implement best-seller toggle.
Phase completion: Admin can manage products, categories, brands, images and product variations.

Phase 04 — Customer Storefront
4.1 Website layout
- [ ] Create public website layout.
- [ ] Create announcement bar.
- [ ] Create navbar.
- [ ] Add website logo.
- [ ] Add navigation links.
- [ ] Add search input.
- [ ] Add account navigation.
- [ ] Add cart icon.
- [ ] Create responsive mobile menu.
- [ ] Create footer.
- [ ] Add social media links.
- [ ] Add contact information.
- [ ] Add policy links.
4.2 Homepage
- [ ] Create homepage route /.
- [ ] Create hero section.
- [ ] Create promotional banner.
- [ ] Create category section.
- [ ] Fetch categories from API.
- [ ] Display featured categories.
- [ ] Create featured products section.
- [ ] Fetch featured products.
- [ ] Create new arrivals section.
- [ ] Fetch new arrivals.
- [ ] Create best sellers section.
- [ ] Fetch best sellers.
- [ ] Create special offers section.
- [ ] Create testimonials section.
- [ ] Create newsletter subscription section.
- [ ] Create homepage responsive layout.
4.3 Product catalog
- [ ] Create /products page.
- [ ] Fetch all active products.
- [ ] Create product grid.
- [ ] Create reusable product card.
- [ ] Display product image.
- [ ] Display product name.
- [ ] Display regular price.
- [ ] Display selling price.
- [ ] Display discount badge.
- [ ] Display product rating.
- [ ] Display availability.
- [ ] Implement product pagination.
- [ ] Add product loading state.
- [ ] Add empty state.
- [ ] Add error state.
4.4 Categories and brands
- [ ] Create /categories page.
- [ ] Display all categories.
- [ ] Create /categories/[slug] page.
- [ ] Fetch products by category.
- [ ] Display subcategories.
- [ ] Create /brands/[slug] page.
- [ ] Fetch products by brand.
- [ ] Handle invalid category slugs.
- [ ] Handle invalid brand slugs.
4.5 Search functionality
- [ ] Create /search page.
- [ ] Implement search input.
- [ ] Connect search input to product API.
- [ ] Implement keyword search.
- [ ] Implement search query parameters.
- [ ] Display search results.
- [ ] Display no-results message.
- [ ] Add search loading state.
- [ ] Implement debounced search.
4.6 Filtering and sorting
- [ ] Create category filter.
- [ ] Create subcategory filter.
- [ ] Create minimum price filter.
- [ ] Create maximum price filter.
- [ ] Create brand filter.
- [ ] Create rating filter.
- [ ] Create stock availability filter.
- [ ] Create discount filter.
- [ ] Create color filter.
- [ ] Create size filter.
- [ ] Implement newest-first sorting.
- [ ] Implement oldest-first sorting.
- [ ] Implement low-to-high price sorting.
- [ ] Implement high-to-low price sorting.
- [ ] Implement highest-rated sorting.
- [ ] Implement most-popular sorting.
- [ ] Implement best-selling sorting.
- [ ] Implement clear-all filters.
- [ ] Verify filtering and sorting on the backend.
4.7 Product details
- [ ] Create /products/[slug] page.
- [ ] Fetch product details by slug.
- [ ] Display product images.
- [ ] Create image gallery.
- [ ] Implement image selection.
- [ ] Display product name.
- [ ] Display SKU.
- [ ] Display description.
- [ ] Display short description.
- [ ] Display regular price.
- [ ] Display selling price.
- [ ] Display discount percentage.
- [ ] Display specifications.
- [ ] Display available variations.
- [ ] Display stock status.
- [ ] Display product ratings.
- [ ] Display customer reviews.
- [ ] Create related products section.
- [ ] Implement variation selection.
- [ ] Implement quantity selection.
- [ ] Add Add to Cart button.
- [ ] Add Buy Now button.
- [ ] Add Add to Wishlist button.
- [ ] Add product sharing.
- [ ] Handle unavailable products.
- [ ] Handle invalid product slugs.
Phase completion: Visitors can browse, search, filter, sort and explore products.

Phase 05 — Shopping Cart & Wishlist
5.1 Cart database and API
- [ ] Create Cart model.
- [ ] Define customer reference.
- [ ] Define product reference.
- [ ] Define selected variant.
- [ ] Define quantity.
- [ ] Define cart timestamps.
- [ ] Create cart routes.
- [ ] Implement get cart API.
- [ ] Implement add cart item API.
- [ ] Implement update quantity API.
- [ ] Implement remove item API.
- [ ] Implement clear cart API.
- [ ] Protect customer cart APIs.
- [ ] Validate stock before updating cart.
5.2 Cart frontend
- [ ] Create /cart page.
- [ ] Create cart item component.
- [ ] Display product image.
- [ ] Display product name.
- [ ] Display selected variation.
- [ ] Display unit price.
- [ ] Display quantity.
- [ ] Display item subtotal.
- [ ] Implement increase quantity.
- [ ] Implement decrease quantity.
- [ ] Implement remove item.
- [ ] Implement clear cart.
- [ ] Create empty cart UI.
- [ ] Create cart loading state.
- [ ] Implement cart persistence.
5.3 Cart calculations
- [ ] Calculate item subtotal.
- [ ] Calculate total cart subtotal.
- [ ] Calculate discounts.
- [ ] Calculate shipping charges.
- [ ] Calculate applicable taxes.
- [ ] Calculate final payable amount.
- [ ] Recalculate when quantity changes.
- [ ] Recalculate when product price changes.
- [ ] Validate all calculations on the server.
5.4 Wishlist
- [ ] Create Wishlist model.
- [ ] Create wishlist APIs.
- [ ] Implement add to wishlist API.
- [ ] Implement get wishlist API.
- [ ] Implement remove from wishlist API.
- [ ] Create /account/wishlist page.
- [ ] Create wishlist item component.
- [ ] Display saved products.
- [ ] Implement remove from wishlist.
- [ ] Implement move to cart.
- [ ] Display product availability.
- [ ] Handle duplicate wishlist items.
5.5 Additional cart features
- [ ] Implement save cart for later.
- [ ] Implement persistent cart for logged-in users.
- [ ] Implement guest cart if desired.
- [ ] Implement guest-to-customer cart merging.
- [ ] Implement recently viewed products.
Phase completion: Customers can manage their cart and wishlist, with accurate server-side price calculations.

Phase 06 — Customer Account
6.1 Customer dashboard
- [ ] Create /account page.
- [ ] Create customer dashboard layout.
- [ ] Create customer sidebar.
- [ ] Create customer navigation.
- [ ] Display customer name.
- [ ] Display profile picture.
- [ ] Display recent orders.
- [ ] Display order statistics.
- [ ] Protect customer dashboard routes.
6.2 Profile management
- [ ] Create /account/profile.
- [ ] Fetch customer profile.
- [ ] Display customer information.
- [ ] Implement name editing.
- [ ] Implement email information/update flow where supported.
- [ ] Implement phone number editing.
- [ ] Implement profile picture upload.
- [ ] Implement profile picture deletion.
- [ ] Implement profile update API.
- [ ] Test profile editing.
6.3 Address management
- [ ] Create Address model.
- [ ] Define customer reference.
- [ ] Define recipient name.
- [ ] Define phone number.
- [ ] Define division.
- [ ] Define district.
- [ ] Define upazila/thana.
- [ ] Define area.
- [ ] Define street address.
- [ ] Define postal code.
- [ ] Define delivery instructions.
- [ ] Define default address.
- [ ] Create address APIs.
- [ ] Create /account/addresses.
- [ ] Implement add address.
- [ ] Implement edit address.
- [ ] Implement delete address.
- [ ] Implement default address selection.
- [ ] Prevent invalid address updates.
6.4 Account security
- [ ] Create /account/security.
- [ ] Implement password change.
- [ ] Implement current-password verification where applicable.
- [ ] Implement account deletion request.
- [ ] Implement secure logout.
- [ ] Display security-related notifications.
Phase completion: Customers can manage their personal information, addresses and account security.

Phase 07 — Checkout & Order Management
Critical business functionality
7.1 Checkout foundation
- [ ] Create /checkout page.
- [ ] Protect checkout route.
- [ ] Fetch customer information.
- [ ] Fetch customer cart.
- [ ] Validate cart products.
- [ ] Validate selected variations.
- [ ] Validate inventory availability.
7.2 Customer information
- [ ] Display customer name.
- [ ] Display customer email.
- [ ] Collect phone number.
- [ ] Validate customer information.
- [ ] Handle missing information.
7.3 Shipping information
- [ ] Display saved addresses.
- [ ] Implement address selection.
- [ ] Implement new address entry.
- [ ] Collect division.
- [ ] Collect district.
- [ ] Collect upazila/thana.
- [ ] Collect area.
- [ ] Collect street address.
- [ ] Collect postal code where applicable.
- [ ] Collect delivery instructions.
- [ ] Validate shipping information.
7.4 Delivery methods
- [ ] Define standard delivery.
- [ ] Define express delivery.
- [ ] Define home delivery.
- [ ] Define store pickup if required.
- [ ] Calculate delivery charge.
- [ ] Display estimated delivery time.
- [ ] Implement delivery method selection.
7.5 Order review
- [ ] Display ordered products.
- [ ] Display selected variations.
- [ ] Display quantities.
- [ ] Display subtotal.
- [ ] Display discount.
- [ ] Display shipping charge.
- [ ] Display tax if applicable.
- [ ] Display final payable amount.
- [ ] Validate final amount on the server.
7.6 Order database
- [ ] Design Order schema.
- [ ] Define unique order number.
- [ ] Define customer reference.
- [ ] Define order items.
- [ ] Define product snapshots.
- [ ] Define variation snapshots.
- [ ] Define price snapshots.
- [ ] Define shipping address snapshot.
- [ ] Define payment method.
- [ ] Define payment status.
- [ ] Define order status.
- [ ] Define timestamps.
- [ ] Create Order model.
- [ ] Create OrderItem structure.
7.7 Order creation
- [ ] Create order API.
- [ ] Validate customer ownership.
- [ ] Validate product availability.
- [ ] Validate current product prices.
- [ ] Validate quantities.
- [ ] Generate unique order number.
- [ ] Store order item snapshots.
- [ ] Store shipping information.
- [ ] Calculate final order amount.
- [ ] Reserve or deduct stock safely.
- [ ] Create initial order status.
- [ ] Create payment record where applicable.
- [ ] Prevent duplicate order submissions.
- [ ] Return order confirmation information.
7.8 Cash on Delivery
- [ ] Add COD payment option.
- [ ] Create COD order.
- [ ] Set initial payment status.
- [ ] Set initial order status.
- [ ] Display order success page.
- [ ] Display order number.
- [ ] Send order confirmation.
7.9 Customer order management
- [ ] Create /account/orders.
- [ ] Fetch customer's orders.
- [ ] Display order number.
- [ ] Display order date.
- [ ] Display order status.
- [ ] Display payment status.
- [ ] Display order total.
- [ ] Create /account/orders/[id].
- [ ] Display order details.
- [ ] Display shipping details.
- [ ] Display order items.
- [ ] Implement order cancellation for eligible orders.
- [ ] Implement reorder.
- [ ] Implement invoice download.
7.10 Order status lifecycle
- [ ] Define Pending.
- [ ] Define Confirmed.
- [ ] Define Processing.
- [ ] Define Packed.
- [ ] Define Shipped.
- [ ] Define Out for delivery.
- [ ] Define Delivered.
- [ ] Define Cancelled.
- [ ] Define Failed.
- [ ] Define Return requested.
- [ ] Define Returned.
- [ ] Define Refunded.
- [ ] Implement valid status transitions.
- [ ] Create order status timeline.
- [ ] Record actor, date and reason for status changes.
7.11 Admin order management
- [ ] Create /admin/orders.
- [ ] Fetch all orders.
- [ ] Create orders table.
- [ ] Implement order search.
- [ ] Implement status filtering.
- [ ] Implement payment filtering.
- [ ] Implement date filtering.
- [ ] Create /admin/orders/[id].
- [ ] Display complete order details.
- [ ] Implement order confirmation.
- [ ] Implement order status update.
- [ ] Implement order cancellation.
- [ ] Implement invoice printing.
- [ ] Implement order export.
Phase completion: A customer can place a COD order, and the admin can manage the complete order lifecycle.

Phase 08 — Payment Integration
8.1 Payment foundation
- [ ] Create Payment model.
- [ ] Define order reference.
- [ ] Define customer reference.
- [ ] Define transaction ID.
- [ ] Define payment provider.
- [ ] Define payment method.
- [ ] Define payment amount.
- [ ] Define payment status.
- [ ] Define transaction timestamps.
- [ ] Create payment API routes.
8.2 Payment gateway
- [ ] Review SSLCommerz documentation.
- [ ] Create merchant/sandbox account.
- [ ] Configure gateway environment variables.
- [ ] Implement payment initialization API.
- [ ] Generate payment session.
- [ ] Redirect customer to payment gateway.
- [ ] Implement success callback handling.
- [ ] Implement failure callback handling.
- [ ] Implement cancellation callback handling.
- [ ] Implement server-side payment verification.
- [ ] Implement webhook endpoint.
- [ ] Verify webhook signatures.
- [ ] Prevent duplicate payment processing.
- [ ] Update payment status.
- [ ] Update order payment status.
- [ ] Test successful payment.
- [ ] Test failed payment.
- [ ] Test duplicate payment callback.
8.3 Other payment methods
- [ ] Evaluate bKash integration.
- [ ] Evaluate Nagad integration.
- [ ] Evaluate Rocket integration.
- [ ] Evaluate debit/credit card payments.
- [ ] Implement supported methods as required.
8.4 Payment management
- [ ] Create /admin/payments.
- [ ] Display payment transactions.
- [ ] Search transaction IDs.
- [ ] Filter payment statuses.
- [ ] Display payment methods.
- [ ] Display failed transactions.
- [ ] Display payment history.
- [ ] Implement payment reconciliation.
8.5 Refund management
- [ ] Create Refund model.
- [ ] Create refund request API.
- [ ] Implement refund eligibility validation.
- [ ] Implement refund processing.
- [ ] Implement partial refund.
- [ ] Implement full refund.
- [ ] Update payment status.
- [ ] Update order status.
- [ ] Create /admin/refunds.
- [ ] Display refund records.
- [ ] Test refund workflows.
Phase completion: Online payments are verified by the backend, and payment/refund records are properly maintained.

Phase 09 — Advanced Inventory & Shipping
9.1 Inventory management
- [ ] Create Inventory model.
- [ ] Define product reference.
- [ ] Define variant reference.
- [ ] Define available stock.
- [ ] Define reserved stock.
- [ ] Define low-stock threshold.
- [ ] Implement stock-in API.
- [ ] Implement stock-out API.
- [ ] Implement stock adjustment API.
- [ ] Implement stock reservation.
- [ ] Implement stock restoration.
- [ ] Prevent negative stock.
- [ ] Implement SKU-based lookup.
9.2 Inventory history
- [ ] Create InventoryMovement model.
- [ ] Record stock-in operations.
- [ ] Record stock-out operations.
- [ ] Record stock adjustments.
- [ ] Record order-related stock changes.
- [ ] Record cancellation-related restoration.
- [ ] Record responsible admin/system.
- [ ] Record movement reason.
- [ ] Record date and quantity.
- [ ] Create inventory history page.
- [ ] Implement inventory reports.
9.3 Stock alerts
- [ ] Implement low-stock detection.
- [ ] Implement out-of-stock detection.
- [ ] Create low-stock dashboard section.
- [ ] Create out-of-stock dashboard section.
- [ ] Implement stock alerts.
- [ ] Test stock alert behavior.
9.4 Shipping management
- [ ] Create Shipping model.
- [ ] Define delivery zones.
- [ ] Define delivery charges.
- [ ] Define free-delivery threshold.
- [ ] Define estimated delivery time.
- [ ] Create shipping configuration page.
- [ ] Implement delivery charge calculation.
- [ ] Implement shipping history.
- [ ] Create courier provider configuration.
9.5 Courier integrations
- [ ] Review Pathao Courier API.
- [ ] Review Steadfast API.
- [ ] Review RedX API.
- [ ] Select initial courier provider.
- [ ] Configure courier credentials.
- [ ] Implement shipment creation.
- [ ] Implement courier assignment.
- [ ] Generate tracking ID.
- [ ] Implement shipment status updates.
- [ ] Implement delivery tracking.
- [ ] Test courier integration.
9.6 Customer tracking
- [ ] Create /account/orders/[id] tracking section.
- [ ] Display order timeline.
- [ ] Display shipment status.
- [ ] Display courier name.
- [ ] Display tracking number.
- [ ] Display delivery progress.
- [ ] Test customer tracking.
Phase completion: Inventory movements are tracked, and shipping operations can be managed.

Phase 10 — Business Management
10.1 Coupon management
- [ ] Create Coupon model.
- [ ] Define coupon code.
- [ ] Define discount type.
- [ ] Define discount value.
- [ ] Define minimum order amount.
- [ ] Define maximum discount.
- [ ] Define start date.
- [ ] Define expiration date.
- [ ] Define usage limit.
- [ ] Define per-customer usage limit.
- [ ] Define applicable products.
- [ ] Define applicable categories.
- [ ] Define active/inactive status.
- [ ] Implement percentage discounts.
- [ ] Implement fixed-amount discounts.
- [ ] Implement free-shipping coupons.
- [ ] Implement first-order discounts.
- [ ] Implement seasonal discounts.
- [ ] Create coupon validation API.
- [ ] Create coupon application API.
- [ ] Prevent expired coupon usage.
- [ ] Prevent exceeding usage limits.
- [ ] Create /admin/coupons.
- [ ] Implement coupon CRUD.
- [ ] Test coupon calculations.
10.2 Reviews and ratings
- [ ] Create Review model.
- [ ] Define customer reference.
- [ ] Define product reference.
- [ ] Define order item reference.
- [ ] Define rating.
- [ ] Define review text.
- [ ] Define review images.
- [ ] Define review status.
- [ ] Implement create review API.
- [ ] Implement get product reviews API.
- [ ] Implement update review API.
- [ ] Implement delete review API.
- [ ] Implement verified-purchase validation.
- [ ] Restrict reviews to eligible purchases.
- [ ] Prevent duplicate reviews per eligible purchase line.
- [ ] Calculate average product rating.
- [ ] Create /account/reviews.
- [ ] Create /admin/reviews.
- [ ] Implement review approval.
- [ ] Implement review hiding.
- [ ] Implement review reporting.
- [ ] Implement review moderation.
- [ ] Implement admin responses.
10.3 Return management
- [ ] Create Return model.
- [ ] Define order reference.
- [ ] Define order item reference.
- [ ] Define customer reference.
- [ ] Define return reason.
- [ ] Define return description.
- [ ] Define return images if needed.
- [ ] Define return status.
- [ ] Implement return request API.
- [ ] Implement return eligibility validation.
- [ ] Create /account/returns.
- [ ] Display return requests.
- [ ] Implement return request cancellation where eligible.
- [ ] Create /admin/returns.
- [ ] Display return requests.
- [ ] Approve return requests.
- [ ] Reject return requests.
- [ ] Update return status.
- [ ] Implement returned-product inventory handling.
- [ ] Connect eligible returns with refunds.
10.4 Notifications
- [ ] Create Notification model.
- [ ] Define customer reference.
- [ ] Define notification title.
- [ ] Define notification message.
- [ ] Define notification type.
- [ ] Define read/unread status.
- [ ] Implement notification creation service.
- [ ] Implement get notifications API.
- [ ] Implement mark-as-read API.
- [ ] Implement delete notification API.
- [ ] Create /account/notifications.
- [ ] Create notification list.
- [ ] Add notification badge.
- [ ] Implement welcome email.
- [ ] Implement verification email.
- [ ] Implement order confirmation email.
- [ ] Implement payment confirmation email.
- [ ] Implement shipping update email.
- [ ] Implement delivery confirmation email.
- [ ] Implement cancellation email.
- [ ] Implement refund notification.
- [ ] Implement password reset email.
- [ ] Configure SMS notifications if required.
- [ ] Implement marketing consent management.
10.5 Customer support
- [ ] Create SupportTicket model.
- [ ] Define ticket number.
- [ ] Define customer reference.
- [ ] Define ticket subject.
- [ ] Define ticket description.
- [ ] Define ticket status.
- [ ] Implement create support ticket API.
- [ ] Implement customer ticket history.
- [ ] Implement ticket replies.
- [ ] Create customer support page.
- [ ] Create admin support page.
- [ ] Implement ticket assignment.
- [ ] Implement ticket status updates.
- [ ] Implement ticket resolution.
10.6 Website content management
- [ ] Create Banner model.
- [ ] Implement banner CRUD.
- [ ] Implement banner image upload.
- [ ] Implement promotional announcements.
- [ ] Implement featured product selection.
- [ ] Implement homepage content management.
- [ ] Implement navigation menu management.
- [ ] Implement footer management.
- [ ] Create About page.
- [ ] Create Contact page.
- [ ] Create FAQ page.
- [ ] Create Privacy Policy page.
- [ ] Create Terms and Conditions page.
- [ ] Create Return and Refund Policy page.
- [ ] Create /admin/content.
- [ ] Implement content editing.
- [ ] Implement content publishing.
10.7 Newsletter
- [ ] Create newsletter subscriber model.
- [ ] Create newsletter subscription API.
- [ ] Create newsletter form.
- [ ] Validate email addresses.
- [ ] Prevent duplicate subscriptions.
- [ ] Implement unsubscribe functionality.
- [ ] Create subscriber management page.
- [ ] Implement promotional email campaigns with consent.
10.8 Additional business features
- [ ] Implement product comparison.
- [ ] Implement recently viewed products.
- [ ] Implement abandoned cart tracking.
- [ ] Implement abandoned cart email reminders.
- [ ] Implement loyalty points.
- [ ] Implement referral system.
- [ ] Implement product questions and answers.
- [ ] Plan gift card functionality.
- [ ] Plan multi-language functionality.
Phase completion: Your store has the essential business management features and the foundation for more advanced customer engagement.

Phase 11 — Admin Analytics & Reporting
11.1 Dashboard statistics
- [ ] Create dashboard statistics API.
- [ ] Calculate total revenue.
- [ ] Calculate total orders.
- [ ] Calculate total customers.
- [ ] Calculate total products.
- [ ] Calculate pending orders.
- [ ] Calculate processing orders.
- [ ] Calculate delivered orders.
- [ ] Calculate cancelled orders.
- [ ] Calculate low-stock products.
- [ ] Calculate out-of-stock products.
- [ ] Fetch recent orders.
- [ ] Fetch top-selling products.
11.2 Analytics filters
- [ ] Implement Today filter.
- [ ] Implement Yesterday filter.
- [ ] Implement Last 7 Days filter.
- [ ] Implement Last 30 Days filter.
- [ ] Implement This Month filter.
- [ ] Implement Last Month filter.
- [ ] Implement Custom Date Range filter.
- [ ] Validate date range calculations.
11.3 Dashboard visualization
- [ ] Create revenue chart.
- [ ] Create order statistics chart.
- [ ] Create sales overview.
- [ ] Create top-selling products section.
- [ ] Create recent orders section.
- [ ] Create customer statistics.
- [ ] Connect dashboard components with APIs.
- [ ] Implement loading states.
- [ ] Implement empty states.
- [ ] Implement responsive dashboard charts.
11.4 Business reports
- [ ] Create sales report API.
- [ ] Create order report API.
- [ ] Create product performance report.
- [ ] Create inventory report.
- [ ] Create customer report.
- [ ] Create payment report.
- [ ] Create refund report.
- [ ] Create /admin/reports.
- [ ] Implement report date filters.
- [ ] Implement CSV export.
- [ ] Implement order data export.
- [ ] Implement invoice printing.
11.5 Admin users and permissions
- [ ] Create admin management page.
- [ ] Create admin accounts.
- [ ] Implement admin role assignment.
- [ ] Define granular permissions.
- [ ] Implement permission updates.
- [ ] Implement admin suspension.
- [ ] Implement admin reactivation.
- [ ] Implement permission-based UI.
- [ ] Implement server-side permission enforcement.
- [ ] Protect sensitive settings.
- [ ] Implement admin activity logs.
- [ ] Create /admin/activity-logs.
- [ ] Test role and permission restrictions.
Phase completion: The Super Admin can monitor business performance and control administrative access.

Phase 12 — Testing & Production Deployment
Required before public launch
12.1 Unit testing
- [ ] Configure Vitest.
- [ ] Test price calculation functions.
- [ ] Test discount calculation functions.
- [ ] Test coupon validation.
- [ ] Test order status transitions.
- [ ] Test inventory calculation.
- [ ] Test reusable utilities.
- [ ] Test validation schemas.
12.2 API and integration testing
- [ ] Test registration API.
- [ ] Test login API.
- [ ] Test product APIs.
- [ ] Test category APIs.
- [ ] Test brand APIs.
- [ ] Test cart APIs.
- [ ] Test wishlist APIs.
- [ ] Test checkout APIs.
- [ ] Test order APIs.
- [ ] Test payment APIs.
- [ ] Test inventory APIs.
- [ ] Test refund APIs.
- [ ] Test customer APIs.
- [ ] Test admin APIs.
12.3 Authentication and authorization testing
- [ ] Test customer authentication.
- [ ] Test admin authentication.
- [ ] Test session expiration.
- [ ] Test protected routes.
- [ ] Test customer access restrictions.
- [ ] Test admin access restrictions.
- [ ] Test Super Admin permissions.
- [ ] Test unauthorized API requests.
- [ ] Test customer data ownership.
12.4 E-commerce business testing
- [ ] Test complete customer registration.
- [ ] Test product browsing.
- [ ] Test product search and filtering.
- [ ] Test adding products to cart.
- [ ] Test wishlist operations.
- [ ] Test checkout.
- [ ] Test COD orders.
- [ ] Test successful online payment.
- [ ] Test failed online payment.
- [ ] Test order cancellation.
- [ ] Test stock restoration.
- [ ] Test returns.
- [ ] Test refunds.
- [ ] Test invoice generation.
- [ ] Test order tracking.
12.5 Critical security and business scenarios
- [ ] Prevent purchasing out-of-stock products.
- [ ] Prevent two customers from purchasing the same last available item.
- [ ] Prevent customers from accessing other customers' orders.
- [ ] Prevent customers from accessing admin APIs.
- [ ] Prevent failed payments from being marked as paid.
- [ ] Prevent duplicate payment callbacks.
- [ ] Restore inventory after eligible cancellations.
- [ ] Prevent expired coupons from being used.
- [ ] Prevent browser-side price manipulation.
- [ ] Prevent unauthorized admins from accessing restricted features.
12.6 Frontend testing
- [ ] Test all navigation links.
- [ ] Test all buttons.
- [ ] Test all forms.
- [ ] Test form validation.
- [ ] Test loading states.
- [ ] Test empty states.
- [ ] Test error states.
- [ ] Test modal dialogs.
- [ ] Test mobile layout.
- [ ] Test tablet layout.
- [ ] Test desktop layout.
- [ ] Test keyboard navigation.
- [ ] Test accessibility.
12.7 Security preparation
- [ ] Configure secure password hashing.
- [ ] Verify session security.
- [ ] Implement server-side input validation.
- [ ] Implement input sanitization where needed.
- [ ] Configure rate limiting.
- [ ] Protect against NoSQL injection.
- [ ] Protect against XSS.
- [ ] Configure CSRF protection where applicable.
- [ ] Configure secure HTTP headers.
- [ ] Configure HTTPS.
- [ ] Configure secure cookies.
- [ ] Validate file uploads.
- [ ] Verify payment webhooks.
- [ ] Configure environment secrets.
- [ ] Update dependencies.
- [ ] Review admin activity logging.
- [ ] Test database backup and recovery.
12.8 Performance and SEO
- [ ] Optimize product images.
- [ ] Implement pagination.
- [ ] Optimize database queries.
- [ ] Add appropriate database indexes.
- [ ] Implement caching where appropriate.
- [ ] Reduce unnecessary frontend requests.
- [ ] Check Core Web Vitals.
- [ ] Optimize Largest Contentful Paint.
- [ ] Optimize Interaction to Next Paint.
- [ ] Minimize Cumulative Layout Shift.
- [ ] Add page metadata.
- [ ] Add product metadata.
- [ ] Add sitemap.
- [ ] Add robots.txt.
- [ ] Implement canonical URLs where needed.
- [ ] Test product page SEO.
12.9 Deployment
- [ ] Prepare production environment variables.
- [ ] Configure production MongoDB.
- [ ] Configure production image storage.
- [ ] Deploy Next.js frontend.
- [ ] Deploy Express backend.
- [ ] Configure frontend production API URL.
- [ ] Configure CORS for production.
- [ ] Configure production domain.
- [ ] Configure HTTPS.
- [ ] Configure SMTP/email provider.
- [ ] Configure payment gateway production credentials.
- [ ] Test production payment workflow.
- [ ] Configure automated database backups.
- [ ] Configure error monitoring with Sentry.
- [ ] Configure website analytics.
- [ ] Test the complete production application.
- [ ] Publish the website.
Phase completion: Your application is ready for a controlled production launch.


MVP vs Full Production: What should you build first?
Your SRS already distinguishes between MVP and full production. I recommend following that distinction strictly.
Stage 1 — MVP
Build first

Your first goal is a working e-commerce website where customers can purchase products and admins can manage the business.
- Authentication
- Homepage
- Product catalog
- Product details
- Product search and basic filters
- Shopping cart
- Wishlist
- Checkout
- Cash on Delivery
- Customer dashboard
- Product management
- Basic inventory
- Order management
- Basic reviews
- Basic return policy
- Basic email notifications

Stage 2 — Production expansion
After MVP

Improve the application to support real business operations.
- Online payment gateways
- Advanced inventory management
- Automated courier integration
- Full refund automation
- Coupon management
- Advanced analytics
- Customer support
- Advanced notifications
- Admin permissions
- Activity logs
- Product comparison
- Abandoned cart
- Loyalty points
- Referral system
- Gift cards
- Multi-language

How to work on each task
I recommend using this development cycle for every individual feature.
Feature development workflow
1. Understand the requirement
   
   Understand what the feature does and why the business needs it.
2. Plan the database
   
   Identify the required schema, fields, relationships and indexes.
3. Build the backend
   
   Create model → validation → service → controller → route.
4. Test the API
   
   Test successful requests, invalid data, errors and authorization using Postman.
5. Build the frontend
   
   Create UI → connect API → implement interactions → handle loading and errors.
6. Test the complete feature
   
   Test the customer/admin workflow and verify database changes.
7. Commit your work
   
   Save the completed feature in Git and move to the next task.

Your project progress tracker
You can use this tracker to keep track of your development progress.
Development progress
0%



0 of 12 phases completed
[ ] Phase 01 — Project Foundation
[ ] Phase 02 — Authentication & Authorization
[ ] Phase 03 — Admin Product Management
[ ] Phase 04 — Customer Storefront
[ ] Phase 05 — Shopping Cart & Wishlist
[ ] Phase 06 — Customer Account
[ ] Phase 07 — Checkout & Order Management
[ ] Phase 08 — Payment Integration
[ ] Phase 09 — Advanced Inventory & Shipping
[ ] Phase 10 — Business Management
[ ] Phase 11 — Admin Analytics & Reporting
[ ] Phase 12 — Testing & Production Deployment
Reset progressThis is a conversation-level tracker. Keep a separate copy in Notion or your project documentation for persistent tracking.
My advice before you start
There is one important thing I want you to avoid: don't try to develop the entire application simultaneously.

For example, when working on Product Management:
1. Complete the Product schema.
2. Complete product creation API.
3. Test product creation.
4. Complete product retrieval API.
5. Test product retrieval.
6. Complete product update API.
7. Test product update.
8. Complete product deletion/archive API.
9. Test product deletion.
10. Build the product management UI.
11. Connect the UI with the backend.
12. Test the entire product management workflow.