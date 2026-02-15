# Design Document: ShopSage AI E-commerce Platform

## Overview

ShopSage is an AI-powered e-commerce platform that revolutionizes online shopping through conversational commerce and generative UI. The system architecture consists of three main layers:

1. **Frontend Layer**: Next.js 15 application with React 19, TypeScript, and Tambo SDK for dynamic UI rendering
2. **Backend Layer**: FastAPI server orchestrating 5 specialized AI agents and managing business logic
3. **Data Layer**: MongoDB Atlas for persistent storage and session management

The key innovation is the generative UI pattern where the backend's UI Decision Engine analyzes user intent and dynamically selects which UI component to render, creating a fluid shopping experience that morphs from product grids to budget sliders, comparison tables, virtual try-on studios, and checkout wizards based on conversational context.

## Architecture

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                          USER BROWSER                            │
│                     http://localhost:3000                        │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ HTTP/WebSocket
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND LAYER (Next.js)                      │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  • Chat Interface (MessageList, InputBox)                 │ │
│  │  • Tambo Renderer (Dynamic Component Loader)              │ │
│  │  • 10 UI Components (ProductGrid, BudgetSlider, etc.)     │ │
│  │  • Context Providers (Auth, Cart)                         │ │
│  └────────────────────────────────────────────────────────────┘ │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         │ REST API (JSON)
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND LAYER (FastAPI)                       │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  API Router                                                │ │
│  │  • /chat → Agent Orchestrator                             │ │
│  │  • /auth/* → Authentication Service                       │ │
│  │  • /cart/* → Cart Management                              │ │
│  │  • /checkout → Order Processing                           │ │
│  │  • /virtual-tryon → Computer Vision Pipeline             │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  UI Decision Engine                                        │ │
│  │  • Intent Classification (Pattern Matching)               │ │
│  │  • Component Selection (Priority Rules)                   │ │
│  │  • Props Generation (Context-based)                       │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  AI Agents Layer                                          │ │
│  │  • Product Finder Agent (Search & Scrape)                 │ │
│  │  • Recommendation Agent (Gemini-powered)                  │ │
│  │  • Order Placement Agent (Cart & Checkout)                │ │
│  │  • Virtual Try-On Agent (MediaPipe + Geometry)            │ │
│  │  • Export Agent (PDF Generation)                          │ │
│  └────────────────────────────────────────────────────────────┘ │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                  DATA & EXTERNAL SERVICES                        │
│  • MongoDB Atlas (Users, Carts, Orders)                         │
│  • Google Gemini API (AI Intelligence)                          │
│  • Cymbal Shops (Product Catalog)                               │
│  • MediaPipe (Face Detection)                                   │
└─────────────────────────────────────────────────────────────────┘
```


### Data Flow Architecture

```
User Input → Frontend Chat Interface
    ↓
POST /api/agent (Next.js API Route)
    ↓
Forward to Backend /chat
    ↓
Agent Orchestrator
    ↓
┌─────────────────────────────────────┐
│  1. Parse user message              │
│  2. Route to appropriate agent      │
│  3. Execute agent logic             │
│  4. Collect agent response          │
└─────────────────────────────────────┘
    ↓
UI Decision Engine
    ↓
┌─────────────────────────────────────┐
│  1. Analyze user intent             │
│  2. Match against decision rules    │
│  3. Select UI component             │
│  4. Generate component props        │
└─────────────────────────────────────┘
    ↓
Response: {
    agent_response: "Found 12 sunglasses",
    ui_component: "ProductGrid",
    ui_props: { products: [...], columns: 3 },
    ui_reason: "User wants to browse products"
}
    ↓
Frontend receives response
    ↓
Tambo Renderer validates props
    ↓
Dynamic component renders
    ↓
User sees morphed interface
```

### Technology Stack

**Frontend:**
- Framework: Next.js 15 (App Router)
- UI Library: React 19
- Language: TypeScript
- Styling: Tailwind CSS
- State Management: React Context API
- UI Components: shadcn/ui + custom components
- AI Integration: Tambo SDK
- Package Manager: Bun

**Backend:**
- Framework: FastAPI (Python 3.10+)
- AI: Google Gemini 2.5 Flash
- Computer Vision: MediaPipe, OpenCV
- Web Scraping: BeautifulSoup, Requests
- PDF Generation: ReportLab
- Image Processing: Pillow, rembg

**Database:**
- Primary: MongoDB Atlas
- Collections: users, carts, orders
- Fallback: In-memory session storage

**External Services:**
- Google Gemini API (AI intelligence)
- Cymbal Shops (product catalog)
- MediaPipe (face detection models)

## Components and Interfaces

### Frontend Components

#### 1. Chat Interface Components

**ChatInterface.tsx**
```typescript
interface ChatInterfaceProps {
  sessionId: string;
  onMessageSend: (message: string) => Promise<void>;
}

interface Message {
  id: string;
  role: 'user' | 'agent';
  content: string;
  timestamp: Date;
}
```

**MessageList.tsx**
```typescript
interface MessageListProps {
  messages: Message[];
  isLoading: boolean;
}
```

**InputBox.tsx**
```typescript
interface InputBoxProps {
  onSend: (message: string) => void;
  disabled: boolean;
  placeholder?: string;
}
```

#### 2. Tambo UI Components

**ProductGrid.tsx**
```typescript
interface ProductGridProps {
  products: Product[];
  columns: number;
  showAddToCart: boolean;
  onAddToCart?: (productId: string) => void;
}

interface Product {
  id: string;
  name: string;
  price: number;
  image: string;
  rating?: number;
  inStock: boolean;
}
```

**BudgetSlider.tsx**
```typescript
interface BudgetSliderProps {
  minPrice: number;
  maxPrice: number;
  currentRange: [number, number];
  matchingProducts: number;
  products: Product[];
  onRangeChange: (range: [number, number]) => void;
}
```

**ComparisonTable.tsx**
```typescript
interface ComparisonTableProps {
  products: Product[];
  features: string[];
  highlightBest: boolean;
  allowAddToCart: boolean;
}
```

**TryOnStudio.tsx**
```typescript
interface TryOnStudioProps {
  productId: string;
  productImage: string;
  enableCamera: boolean;
  instructions: string;
  onTryOnComplete: (resultImage: string) => void;
}
```

**CheckoutWizard.tsx**
```typescript
interface CheckoutWizardProps {
  cartItems: CartItem[];
  currentStep: 'review' | 'shipping' | 'payment';
  expressMode: boolean;
  shippingCost: number;
  onComplete: (orderData: OrderData) => void;
}

interface CartItem {
  id: string;
  name: string;
  price: number;
  quantity: number;
  image: string;
}
```

**OutfitBoard.tsx**
```typescript
interface OutfitBoardProps {
  baseProduct: Product;
  suggestions: Product[];
  totalPrice: number;
  onAddAll: () => void;
}
```


### Backend Components

#### 1. API Endpoints

**Authentication Endpoints**
```python
POST /auth/signup
Request: {
    email: str,
    username: str,
    password: str
}
Response: {
    status: str,
    token: str,
    user: { id: str, email: str, username: str },
    message: str
}

POST /auth/login
Request: {
    email: str,
    password: str
}
Response: {
    status: str,
    token: str,
    user: { id: str, email: str },
    message: str
}

GET /auth/me
Headers: { Authorization: "Bearer <token>" }
Response: {
    id: str,
    email: str,
    username: str,
    full_name: str
}
```

**Chat Endpoint**
```python
POST /chat
Request: {
    message: str,
    session_id: Optional[str]
}
Response: {
    agent_response: str,
    ui_component: str,
    ui_props: dict,
    ui_reason: str,
    context: dict
}
```

**Cart Endpoints**
```python
POST /cart/add
Headers: { Authorization: "Bearer <token>" }
Request: {
    product_id: str,
    product_name: str,
    price: float,
    quantity: int,
    image: str
}
Response: {
    status: str,
    cart: List[CartItem],
    total_items: int,
    message: str
}

GET /cart/{session_id}
Response: {
    status: str,
    cart: List[CartItem],
    total_price: float,
    ui_component: str,
    ui_props: dict
}

POST /cart/remove
Request: {
    product_id: str
}
Response: {
    status: str,
    cart: List[CartItem],
    total_items: int
}
```

**Order Endpoints**
```python
POST /checkout
Headers: { Authorization: "Bearer <token>" }
Request: {
    shipping_info: {
        name: str,
        address: str,
        city: str,
        state: str,
        zip: str,
        phone: str
    }
}
Response: {
    status: str,
    order: {
        order_id: str,
        items: List[CartItem],
        total: float,
        status: str,
        date: str
    },
    message: str
}

GET /orders/{session_id}
Headers: { Authorization: "Bearer <token>" }
Response: {
    status: str,
    orders: List[Order],
    total_orders: int,
    ui_component: str,
    ui_props: dict
}
```

**Virtual Try-On Endpoint**
```python
POST /virtual-tryon
Content-Type: multipart/form-data
Request: {
    user_image: File,
    product_id: str
}
Response: {
    status: str,
    result_image: str,  # base64-encoded PNG
    product_name: str,
    method_used: str,
    placement: {
        x: int,
        y: int,
        scale: float,
        rotation: int
    }
}
```

**Export Endpoint**
```python
POST /export/pdf
Headers: { Authorization: "Bearer <token>" }
Request: {
    order_id: str,
    session_id: str
}
Response: PDF file (application/pdf)
```

#### 2. AI Agents

**Product Finder Agent**
```python
class ProductFinderAgent:
    def search_products(self, query: str) -> dict:
        """
        Search and scrape products from Cymbal Shops
        
        Args:
            query: User search query
            
        Returns:
            {
                'status': 'success' | 'error',
                'products': List[Product],
                'message': str
            }
        """
        
    def scrape_product_page(self, url: str) -> Product:
        """
        Scrape individual product details
        
        Args:
            url: Product page URL
            
        Returns:
            Product with id, name, price, image, description
        """
```

**Recommendation Agent**
```python
class RecommendationAgent:
    def get_recommendations(self, context: dict) -> List[Product]:
        """
        Generate AI-powered product recommendations
        
        Args:
            context: {
                'cart_items': List[CartItem],
                'browse_history': List[Product],
                'user_preferences': dict
            }
            
        Returns:
            List of recommended products with reasoning
        """
        
    def analyze_preferences(self, user_data: dict) -> dict:
        """
        Analyze user preferences using Gemini
        
        Args:
            user_data: User interaction data
            
        Returns:
            Preference profile
        """
```

**Order Placement Agent**
```python
class OrderPlacementAgent:
    def add_to_cart(self, user_id: str, item: CartItem) -> dict:
        """
        Add item to user's cart
        
        Args:
            user_id: User identifier
            item: Cart item to add
            
        Returns:
            Updated cart state
        """
        
    def process_checkout(self, user_id: str, shipping_info: dict) -> Order:
        """
        Process checkout and create order
        
        Args:
            user_id: User identifier
            shipping_info: Shipping details
            
        Returns:
            Created order
        """
        
    def parse_shipping_info(self, natural_language: str) -> dict:
        """
        Parse shipping info from natural language
        
        Args:
            natural_language: "Ship to John Doe, 123 Main St, NYC 10001"
            
        Returns:
            Structured shipping info dict
        """
```

**Virtual Try-On Agent**
```python
class VirtualTryOnAgent:
    def process_tryon(self, user_image: bytes, product_id: str) -> dict:
        """
        Process virtual try-on request
        
        Args:
            user_image: User photo bytes
            product_id: Product to try on
            
        Returns:
            {
                'status': str,
                'result_image': str,  # base64
                'placement': dict
            }
        """
        
    def upscale_image(self, image: np.ndarray) -> np.ndarray:
        """
        Upscale image to minimum 800px width
        
        Args:
            image: Input image array
            
        Returns:
            Upscaled image array
        """
        
    def detect_face_landmarks(self, image: np.ndarray) -> dict:
        """
        Detect facial landmarks using MediaPipe
        
        Args:
            image: Input image array
            
        Returns:
            {
                'left_eye': (x, y),
                'right_eye': (x, y),
                'nose_bridge': (x, y),
                'eye_distance': float,
                'angle': float
            }
        """
        
    def calculate_placement(self, landmarks: dict) -> dict:
        """
        Calculate product placement using deterministic geometry
        
        Args:
            landmarks: Facial landmark coordinates
            
        Returns:
            {
                'x': int,
                'y': int,
                'scale': float,
                'rotation': int
            }
        """
        
    def overlay_product(self, background: Image, product: Image, 
                       placement: dict) -> Image:
        """
        Overlay product on user image
        
        Args:
            background: User photo
            product: Product image (normalized)
            placement: Placement parameters
            
        Returns:
            Composite image
        """
```

**Export Agent**
```python
class ExportAgent:
    def generate_order_pdf(self, order_data: dict, user_id: str) -> dict:
        """
        Generate PDF invoice for order
        
        Args:
            order_data: Order details
            user_id: User identifier
            
        Returns:
            {
                'status': str,
                'pdf_base64': str,
                'filename': str
            }
        """
        
    def format_invoice(self, order: Order) -> bytes:
        """
        Format order as professional PDF invoice
        
        Args:
            order: Order object
            
        Returns:
            PDF bytes
        """
```

#### 3. UI Decision Engine

```python
class UIDecisionEngine:
    def __init__(self):
        self.components = [
            "ProductGrid", "BudgetSlider", "ComparisonTable",
            "TryOnStudio", "CheckoutWizard", "OutfitBoard",
            "BundleBuilder", "CartOptimizer", "DealPanel", "PriceChart"
        ]
        
        self.rules = [
            {
                'keywords': ['login', 'sign in', 'sign up'],
                'component': 'LoginForm',
                'priority': 100
            },
            {
                'keywords': ['try on', 'wear', 'how would it look'],
                'component': 'TryOnStudio',
                'priority': 95
            },
            {
                'keywords': ['checkout', 'buy now', 'purchase'],
                'component': 'CheckoutWizard',
                'priority': 90
            },
            {
                'keywords': ['compare', 'vs', 'difference'],
                'component': 'ComparisonTable',
                'priority': 85
            },
            {
                'keywords': ['cheap', 'budget', 'under', 'price range'],
                'component': 'BudgetSlider',
                'priority': 80
            },
            {
                'keywords': ['outfit', 'style', 'match', 'goes with'],
                'component': 'OutfitBoard',
                'priority': 75
            },
            {
                'keywords': ['show', 'find', 'search', 'products'],
                'component': 'ProductGrid',
                'priority': 50
            }
        ]
    
    def decide_ui_component(self, user_message: str, 
                           agent_response: str, 
                           context: dict) -> UIConfig:
        """
        Decide which UI component to render
        
        Args:
            user_message: User's input
            agent_response: Agent's response
            context: Session context
            
        Returns:
            UIConfig with component_name, props, and reason
        """
        
    def generate_props(self, component_name: str, context: dict) -> dict:
        """
        Generate component-specific props from context
        
        Args:
            component_name: Selected component
            context: Session context
            
        Returns:
            Props dictionary for component
        """
```


## Data Models

### User Model

```python
class User:
    _id: ObjectId
    email: str  # Unique, indexed
    username: str
    password: str  # bcrypt hashed
    full_name: str
    phone: str
    address: str
    created_at: datetime
    
    @staticmethod
    def create(email: str, username: str, hashed_password: str) -> User
    
    @staticmethod
    def find_by_email(email: str) -> Optional[User]
    
    @staticmethod
    def find_by_id(user_id: str) -> Optional[User]
```

### Cart Model

```python
class Cart:
    _id: ObjectId
    user_id: str  # Indexed
    items: List[CartItem]
    created_at: datetime
    updated_at: datetime
    
    @staticmethod
    def get_or_create(user_id: str) -> Cart
    
    @staticmethod
    def add_item(user_id: str, item: CartItem) -> Cart
    
    @staticmethod
    def remove_item(user_id: str, product_id: str) -> Cart
    
    @staticmethod
    def clear(user_id: str) -> None

class CartItem:
    id: str  # Product ID
    name: str
    price: float
    quantity: int
    image: str
```

### Order Model

```python
class Order:
    _id: ObjectId
    user_id: str  # Indexed
    items: List[CartItem]
    shipping_info: ShippingInfo
    total: float
    status: str  # 'confirmed', 'shipped', 'delivered'
    created_at: datetime
    
    @staticmethod
    def create(user_id: str, items: List[CartItem], 
              shipping_info: dict, total: float) -> Order
    
    @staticmethod
    def get_user_orders(user_id: str) -> List[Order]
    
    @staticmethod
    def update_status(order_id: str, status: str) -> Order

class ShippingInfo:
    name: str
    address: str
    city: str
    state: str
    zip: str
    phone: str
```

### Session Context Model

```python
class SessionContext:
    session_id: str
    products: List[Product]  # Recently viewed
    cart_items: List[CartItem]
    history: List[Message]  # Conversation history
    user_id: Optional[str]
    created_at: datetime
    last_activity: datetime
```

### Product Model

```python
class Product:
    id: str  # From Cymbal Shops
    name: str
    price: float
    image: str
    rating: Optional[float]
    inStock: bool
    category: Optional[str]
    description: Optional[str]
```

### Virtual Try-On Models

```python
class FaceLandmarks:
    left_eye: Tuple[int, int]
    right_eye: Tuple[int, int]
    nose_bridge: Tuple[int, int]
    eye_distance: float
    angle: float  # In degrees

class PlacementData:
    x: int  # X coordinate
    y: int  # Y coordinate
    scale: float  # Scale factor
    rotation: int  # Rotation angle in degrees
    
    # Calibration constants
    WIDTH_MULTIPLIER: float = 1.9
    X_OFFSET: int = -18
    Y_OFFSET: int = -22
    ANGLE_THRESHOLD: int = 10
```

### UI Configuration Model

```python
class UIConfig:
    component_name: str
    props: dict
    reason: str
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I identified several areas where properties can be combined or where one property implies another:

**Authentication & Security:**
- Properties 1.1, 1.6, and 19.1-19.2 all relate to password hashing - can be combined into one comprehensive property
- Properties 1.3, 15.3, 15.4, and 19.3 all relate to JWT validation - can be combined

**Cart Operations:**
- Properties 6.1 and 6.2 both test cart storage but for different user types - keep separate as they test different code paths
- Properties 6.5 and 6.6 both test item removal - can be combined as 6.6 is a special case of 6.5

**Error Handling:**
- Properties 17.4 and 19.6 both test that internal details aren't exposed - can be combined
- Properties 17.6 and 17.7 test input validation - can be combined into one comprehensive property

**UI Decision Engine:**
- Properties 13.1, 13.2, 13.3 all test the decision rule application - can be combined into one property about rule processing
- Properties 3.1, 4.1, 7.3, 11.1 all test intent detection for different components - these should remain separate as they test different intents

**Virtual Try-On:**
- Properties 5.4, 5.5, 5.6, 5.7 all test geometric calculations - can be combined into one comprehensive geometry property
- Property 5.10 (base64 encoding) is redundant with 5.11 (response completeness) - combine

**Response Structure:**
- Properties 8.2, 9.4, 13.5, 15.5 all test response completeness - can be combined into one property about API response structure

After reflection, I'll write consolidated properties that provide unique validation value without redundancy.

### Correctness Properties

#### Authentication and Security Properties

Property 1: Password Security Invariant
*For any* user account creation or password update, the stored password SHALL be bcrypt-hashed with salt and SHALL never equal the plain text password
**Validates: Requirements 1.1, 1.6, 19.1, 19.2**

Property 2: JWT Authentication Round Trip
*For any* valid user credentials, authenticating and then using the returned JWT token SHALL successfully access protected resources
**Validates: Requirements 1.2, 1.3, 15.3, 15.4, 19.3**

Property 3: Token Expiration Timing
*For any* JWT token issued at time T, the token SHALL be valid for requests made before T+24 hours and SHALL be rejected for requests made at or after T+24 hours
**Validates: Requirements 1.7**

Property 4: Duplicate Email Prevention
*For any* existing user email, attempting to register a new account with that email SHALL fail with an error message
**Validates: Requirements 1.5**

Property 5: Profile Data Completeness
*For any* authenticated user requesting profile information, the response SHALL include email, username, and all saved address fields
**Validates: Requirements 1.4**

#### Product Search and Discovery Properties

Property 6: Product Data Extraction Completeness
*For any* successful product search, all returned products SHALL contain non-empty values for id, name, price, and image fields
**Validates: Requirements 2.3**

Property 7: Price Normalization
*For any* price string extracted from product pages (e.g., "$19.99", "19.99", "$19"), the normalized value SHALL be a positive float
**Validates: Requirements 2.4**

Property 8: Search Result UI Mapping
*For any* product search that returns results, the UI_Decision_Engine SHALL select Product_Grid component
**Validates: Requirements 2.7**

Property 9: HTML Parsing Resilience
*For any* HTML content received from scraping, parsing SHALL either extract valid product data or return an error without crashing
**Validates: Requirements 14.2, 14.3, 14.5**

Property 10: Relative URL Conversion
*For any* relative image URL extracted from product pages, the converted URL SHALL be absolute and start with "http://" or "https://"
**Validates: Requirements 14.4**

#### Budget and Filtering Properties

Property 11: Budget Intent Detection
*For any* user message containing budget keywords ("cheap", "budget", "under", "price range"), the UI_Decision_Engine SHALL select Budget_Slider component
**Validates: Requirements 3.1**

Property 12: Price Range Calculation
*For any* set of products with prices, the calculated minimum SHALL be less than or equal to all product prices, and the maximum SHALL be greater than or equal to all product prices
**Validates: Requirements 3.2**

Property 13: Price Filter Correctness
*For any* price range [min, max] and product set, all filtered products SHALL have prices where min ≤ price ≤ max
**Validates: Requirements 3.3**

Property 14: Matching Product Count Consistency
*For any* filtered product set, the displayed count SHALL equal the length of the filtered products array
**Validates: Requirements 3.4**

#### Comparison Properties

Property 15: Comparison Intent Detection
*For any* user message containing comparison keywords ("compare", "vs", "difference"), the UI_Decision_Engine SHALL select Comparison_Table component
**Validates: Requirements 4.1**

Property 16: Comparison Product Limit
*For any* comparison request, the number of products extracted SHALL be at most 3
**Validates: Requirements 4.2**

Property 17: Comparison Data Completeness
*For any* comparison table rendered, each product SHALL display image, price, rating, and all specified feature values
**Validates: Requirements 4.3**

Property 18: Best Value Identification
*For any* feature in a comparison table, the product with the best value (lowest price, highest rating) SHALL be correctly identified
**Validates: Requirements 4.4**

#### Virtual Try-On Properties

Property 19: Image Upscaling
*For any* uploaded image with width less than 800 pixels, the processed image SHALL have width greater than or equal to 800 pixels
**Validates: Requirements 5.1**

Property 20: Landmark Extraction Completeness
*For any* image where MediaPipe detects a face, the extracted data SHALL include left_eye, right_eye, and nose_bridge coordinates
**Validates: Requirements 5.3**

Property 21: Virtual Try-On Geometry Calculations
*For any* detected face landmarks, the calculated placement SHALL satisfy: (1) eye_distance > 0, (2) ideal_width = eye_distance × 1.9, (3) final_x = nose_x - 18, (4) final_y = nose_y - 22, and (5) if |angle| < 10° then rotation = 0
**Validates: Requirements 5.4, 5.5, 5.6, 5.7**

Property 22: Product Overlay Positioning
*For any* calculated placement coordinates, the overlaid product SHALL be centered at (final_x, final_y) with the specified scale and rotation
**Validates: Requirements 5.8**

Property 23: Try-On Response Completeness
*For any* successful virtual try-on, the response SHALL include base64-encoded result image, product name, and placement metadata (x, y, scale, rotation)
**Validates: Requirements 5.10, 5.11**

#### Cart Management Properties

Property 24: Authenticated Cart Persistence
*For any* authenticated user adding a product, the item SHALL be stored in MongoDB and SHALL persist across sessions
**Validates: Requirements 6.1, 6.7**

Property 25: Unauthenticated Cart Session Storage
*For any* unauthenticated user adding a product, the item SHALL be stored in session memory
**Validates: Requirements 6.2**

Property 26: Cart Duplicate Handling
*For any* product already in the cart, adding the same product again SHALL increment the quantity rather than create a duplicate entry
**Validates: Requirements 6.3**

Property 27: Cart Total Calculation
*For any* cart with items, the total price SHALL equal the sum of (item.price × item.quantity) for all items
**Validates: Requirements 6.4**

Property 28: Cart Item Removal
*For any* item in the cart, removing it or setting quantity to zero SHALL result in the item no longer being in the cart
**Validates: Requirements 6.5, 6.6**

#### Checkout and Order Properties

Property 29: Unauthenticated Checkout Gating
*For any* unauthenticated user attempting checkout, the system SHALL prompt for login and render LoginForm component
**Validates: Requirements 7.1**

Property 30: Authenticated Checkout Flow
*For any* authenticated user initiating checkout, the UI_Decision_Engine SHALL render Checkout_Wizard component
**Validates: Requirements 7.2**

Property 31: Express Checkout Detection
*For any* user message containing express checkout keywords ("fast", "express", "quick"), the Checkout_Wizard SHALL enable express mode
**Validates: Requirements 7.3**

Property 32: Shipping Info Parsing
*For any* natural language shipping address, the parsed result SHALL contain non-empty values for name, address, city, state, and zip fields
**Validates: Requirements 7.4**

Property 33: Order Creation and Cart Clearing
*For any* successful order creation, (1) an Order document SHALL be created in MongoDB with all cart items, shipping info, and total, (2) the user's cart SHALL be empty after creation, and (3) an order ID SHALL be returned
**Validates: Requirements 7.5, 7.6, 7.7**

Property 34: Order History Retrieval
*For any* authenticated user requesting order history, all orders with that user_id SHALL be returned with order ID, date, items, total, and status
**Validates: Requirements 8.1, 8.2, 8.3**

Property 35: Order Status Validity
*For any* order in the system, the status field SHALL be one of: "confirmed", "shipped", or "delivered"
**Validates: Requirements 8.4**

#### PDF Export Properties

Property 36: PDF Generation Completeness
*For any* order exported to PDF, the PDF SHALL contain company header, order number, date, customer information, shipping address, item table with all products, and price totals
**Validates: Requirements 9.1, 9.2, 9.4**

Property 37: PDF Price Formatting
*For any* price value in a generated PDF, the formatted string SHALL include a currency symbol and exactly two decimal places
**Validates: Requirements 9.3**

Property 38: PDF File Response
*For any* successful PDF generation, the response SHALL be a valid PDF file with Content-Type "application/pdf" and filename matching "order_{order_id}.pdf"
**Validates: Requirements 9.5, 9.6**

#### Recommendation Properties

Property 39: Recommendation Context Analysis
*For any* recommendation request, the Recommendation_Agent SHALL analyze Session_Context before generating recommendations
**Validates: Requirements 10.1**

Property 40: Recommendation Count Range
*For any* recommendation response, the number of recommended products SHALL be between 3 and 5 inclusive
**Validates: Requirements 10.4**

Property 41: Recommendation UI Rendering
*For any* recommendation response, the UI_Decision_Engine SHALL render Product_Grid component with a recommendations label
**Validates: Requirements 10.5**

Property 42: Recommendation Fallback
*For any* recommendation request with insufficient context, the system SHALL still return recommendations (popular or trending items)
**Validates: Requirements 10.6**

#### Outfit Builder Properties

Property 43: Outfit Intent Detection
*For any* user message containing outfit keywords ("outfit", "style", "match", "goes with"), the UI_Decision_Engine SHALL select Outfit_Board component
**Validates: Requirements 11.1**

Property 44: Outfit Price Calculation
*For any* outfit with base product and suggestions, the total price SHALL equal the sum of all product prices
**Validates: Requirements 11.4**

Property 45: Outfit Batch Cart Addition
*For any* "Add All to Cart" action on an outfit, all outfit items SHALL be added to the cart with quantity 1
**Validates: Requirements 11.6**

#### Session Management Properties

Property 46: Session Initialization
*For any* new conversation, a Session_Context SHALL be created with a unique session_id
**Validates: Requirements 12.1**

Property 47: Session Context Completeness
*For any* active session, the Session_Context SHALL store products viewed, cart items, and conversation history
**Validates: Requirements 12.2**

Property 48: Context-Aware Processing
*For any* user message, the agent processing and UI decision SHALL include the Session_Context
**Validates: Requirements 12.3, 12.4**

Property 49: Session Persistence by Auth Status
*For any* unauthenticated user, session data SHALL persist in memory until server restart; for any authenticated user, session data SHALL persist in MongoDB across sessions
**Validates: Requirements 12.5, 12.6**

#### UI Decision Engine Properties

Property 50: Decision Rule Priority Processing
*For any* user message matching multiple decision rules, the UI_Decision_Engine SHALL select the component from the rule with the highest priority value
**Validates: Requirements 13.1, 13.2, 13.3**

Property 51: Context-Based Props Generation
*For any* selected UI component, the generated props SHALL be derived from the Session_Context
**Validates: Requirements 13.4**

Property 52: UI Decision Response Structure
*For any* UI decision, the response SHALL contain component_name, props dictionary, and reasoning string
**Validates: Requirements 13.5**

Property 53: Default Component Fallback
*For any* user message with no matching intent keywords, the UI_Decision_Engine SHALL default to Product_Grid component
**Validates: Requirements 13.6**

#### API and Communication Properties

Property 54: API Response Structure Consistency
*For any* API endpoint response, the JSON SHALL contain status, data (or appropriate result field), and message fields
**Validates: Requirements 15.5**

Property 55: Authentication Error Responses
*For any* request with invalid or expired JWT token, the response SHALL have HTTP status 401 and an error message
**Validates: Requirements 15.4**

Property 56: Error Response Safety
*For any* error response, the message SHALL be user-friendly and SHALL NOT contain internal implementation details, stack traces, or database schema information
**Validates: Requirements 17.4, 19.6**

#### Database Properties

Property 57: MongoDB Fallback Behavior
*For any* operation when MongoDB is unavailable, the system SHALL use in-memory storage and SHALL NOT crash
**Validates: Requirements 16.2**

Property 58: Database Document Creation
*For any* user creation, cart modification, or order placement, the corresponding document SHALL be stored in the appropriate MongoDB collection (users, carts, or orders)
**Validates: Requirements 16.3, 16.4, 16.5**

Property 59: ObjectId Serialization
*For any* MongoDB document returned in an API response, ObjectId fields SHALL be converted to string format
**Validates: Requirements 16.6**

#### Input Validation and Error Handling Properties

Property 60: Input Validation and Error Messages
*For any* invalid user input, the system SHALL validate before processing and SHALL return a specific error message indicating which fields are invalid
**Validates: Requirements 17.6, 17.7**

Property 61: Agent Error Handling
*For any* agent encountering an error during processing, the system SHALL log the error and return a user-friendly message without crashing
**Validates: Requirements 17.1**

#### Frontend Rendering Properties

Property 62: Props Schema Validation
*For any* UI component selected for rendering, the Tambo_Renderer SHALL validate props against the component's Zod schema before rendering
**Validates: Requirements 20.2**

Property 63: Invalid Props Error Handling
*For any* component with invalid props, the Tambo_Renderer SHALL display an error message instead of crashing or rendering incorrectly
**Validates: Requirements 20.3**

Property 64: Image Load Fallback
*For any* product image that fails to load, the system SHALL display a placeholder image instead of a broken image icon
**Validates: Requirements 20.7**


## Error Handling

### Error Categories and Strategies

#### 1. Authentication Errors

**Invalid Credentials**
- Status Code: 401 Unauthorized
- Message: "Invalid email or password"
- Action: Prompt user to retry or reset password

**Expired Token**
- Status Code: 401 Unauthorized
- Message: "Session expired. Please login again"
- Action: Redirect to login page, clear stored token

**Missing Token**
- Status Code: 401 Unauthorized
- Message: "Authentication required"
- Action: Render LoginForm component

#### 2. Validation Errors

**Invalid Input Format**
- Status Code: 400 Bad Request
- Message: "Invalid {field_name}: {specific_reason}"
- Examples:
  - "Invalid email: must be a valid email address"
  - "Invalid password: must be at least 8 characters"
  - "Invalid quantity: must be a positive integer"

**Missing Required Fields**
- Status Code: 400 Bad Request
- Message: "Missing required field: {field_name}"
- Action: Return specific field names that are missing

**Duplicate Data**
- Status Code: 409 Conflict
- Message: "Email already registered" or "Product already in cart"
- Action: Suggest alternative action (login instead of signup, update quantity instead of add)

#### 3. Resource Errors

**Not Found**
- Status Code: 404 Not Found
- Message: "Product not found" or "Order not found"
- Action: Suggest browsing catalog or checking order history

**Empty Results**
- Status Code: 200 OK (not an error, but special case)
- Message: "No products found matching your search"
- Action: Suggest alternative search terms or show popular products

**Empty Cart**
- Status Code: 400 Bad Request
- Message: "Cart is empty. Add items before checkout"
- Action: Redirect to product browsing

#### 4. External Service Errors

**Scraping Failure**
- Status Code: 503 Service Unavailable
- Message: "Unable to fetch products at this time. Please try again"
- Action: Log error, retry with exponential backoff, fallback to cached data if available

**Gemini API Failure**
- Status Code: 503 Service Unavailable
- Message: "AI service temporarily unavailable"
- Action: Fallback to rule-based recommendations or cached suggestions

**Database Connection Failure**
- Status Code: 503 Service Unavailable
- Message: "Service temporarily unavailable"
- Action: Fallback to in-memory storage, log error for ops team

#### 5. Virtual Try-On Errors

**No Face Detected**
- Status Code: 400 Bad Request
- Message: "No face detected in image. Please upload a clear photo with your face visible"
- Action: Provide tips for better photos (good lighting, face camera, remove obstructions)

**Image Too Small**
- Status Code: 400 Bad Request (before upscaling)
- Message: "Image resolution too low. Please upload a higher quality photo"
- Action: Automatically upscale if possible, otherwise request better image

**Invalid Image Format**
- Status Code: 400 Bad Request
- Message: "Invalid image format. Please upload JPEG or PNG"
- Action: List supported formats

**Processing Timeout**
- Status Code: 504 Gateway Timeout
- Message: "Image processing took too long. Please try with a smaller image"
- Action: Suggest image size limits

#### 6. Rate Limiting Errors

**Too Many Requests**
- Status Code: 429 Too Many Requests
- Message: "Too many requests. Please try again in {seconds} seconds"
- Headers: `Retry-After: {seconds}`
- Action: Implement exponential backoff on client side

### Error Response Format

All error responses follow a consistent structure:

```json
{
  "status": "error",
  "error": {
    "code": "ERROR_CODE",
    "message": "User-friendly error message",
    "details": {
      "field": "specific_field",
      "reason": "specific_reason"
    }
  },
  "timestamp": "2025-01-15T10:30:00Z"
}
```

### Error Logging Strategy

**Log Levels:**
- ERROR: System errors, external service failures, database errors
- WARN: Validation failures, rate limit hits, empty search results
- INFO: Successful operations, user actions
- DEBUG: Detailed execution flow (development only)

**Log Format:**
```python
{
    "timestamp": "2025-01-15T10:30:00Z",
    "level": "ERROR",
    "service": "virtual_tryon_agent",
    "message": "Face detection failed",
    "context": {
        "user_id": "user_123",
        "product_id": "OLJCESPC7Z",
        "image_size": "321x240"
    },
    "error": {
        "type": "NoFaceDetectedError",
        "stack_trace": "..."
    }
}
```

### Graceful Degradation

**Feature Fallbacks:**
1. **Virtual Try-On unavailable** → Show product images only, disable try-on button
2. **Recommendations unavailable** → Show popular products or recently viewed
3. **Database unavailable** → Use in-memory storage, warn about data loss on restart
4. **Scraping blocked** → Use cached product data, show "last updated" timestamp
5. **AI service down** → Use rule-based UI decisions, simpler recommendations

## Testing Strategy

### Dual Testing Approach

The ShopSage platform requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases (empty cart, no face detected, invalid tokens)
- Integration points between components
- Error conditions and exception handling
- Mock external services (Cymbal Shops, Gemini API, MongoDB)

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must always be true
- Round-trip properties (serialization, parsing)
- Metamorphic properties (relationships between operations)

**Balance:** Avoid writing too many unit tests for cases that property tests cover. Use unit tests for specific examples and edge cases, property tests for general correctness across all inputs.

### Property-Based Testing Configuration

**Library Selection:**
- **Python Backend:** Hypothesis (mature, well-documented, integrates with pytest)
- **TypeScript Frontend:** fast-check (TypeScript-native, good React support)

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Seed-based reproducibility for failed tests
- Shrinking enabled to find minimal failing examples
- Timeout: 30 seconds per property test

**Property Test Tagging:**
Each property-based test must reference its design document property:

```python
# Python example
@given(st.text(), st.text(min_size=8))
def test_password_hashing_property(email, password):
    """
    Feature: shopsage-platform, Property 1: Password Security Invariant
    For any user account creation, the stored password SHALL be bcrypt-hashed
    and SHALL never equal the plain text password
    """
    user = User.create(email=email, username="test", hashed_password=hash_password(password))
    assert user.password != password
    assert bcrypt.checkpw(password.encode(), user.password.encode())
```

```typescript
// TypeScript example
fc.assert(
  fc.property(fc.array(fc.record({
    id: fc.string(),
    price: fc.float({min: 0, max: 1000}),
    quantity: fc.integer({min: 1, max: 10})
  })), (cartItems) => {
    // Feature: shopsage-platform, Property 27: Cart Total Calculation
    // For any cart with items, the total SHALL equal sum of (price × quantity)
    const calculatedTotal = calculateCartTotal(cartItems);
    const expectedTotal = cartItems.reduce((sum, item) => 
      sum + (item.price * item.quantity), 0
    );
    return Math.abs(calculatedTotal - expectedTotal) < 0.01;
  }),
  { numRuns: 100 }
);
```

### Test Organization

#### Backend Tests (Python)

```
OnlineBoutiqueAgent/ecommerce_agent/tests/
├── unit/
│   ├── test_auth.py                    # Authentication unit tests
│   ├── test_database.py                # Database operations
│   ├── test_agents/
│   │   ├── test_product_finder.py      # Product search
│   │   ├── test_recommendation.py      # Recommendations
│   │   ├── test_order_placement.py     # Cart & checkout
│   │   ├── test_virtual_tryon.py       # Try-on logic
│   │   └── test_export.py              # PDF generation
│   └── test_ui_engine.py               # UI decision logic
│
├── property/
│   ├── test_auth_properties.py         # Properties 1-5
│   ├── test_search_properties.py       # Properties 6-10
│   ├── test_cart_properties.py         # Properties 24-28
│   ├── test_tryon_properties.py        # Properties 19-23
│   ├── test_order_properties.py        # Properties 29-35
│   └── test_ui_properties.py           # Properties 50-53
│
├── integration/
│   ├── test_api_endpoints.py           # End-to-end API tests
│   ├── test_chat_flow.py               # Complete chat flows
│   └── test_checkout_flow.py           # Complete checkout flows
│
└── conftest.py                         # Pytest fixtures
```

#### Frontend Tests (TypeScript)

```
frontend/tests/
├── unit/
│   ├── components/
│   │   ├── ProductGrid.test.tsx
│   │   ├── BudgetSlider.test.tsx
│   │   ├── ComparisonTable.test.tsx
│   │   ├── TryOnStudio.test.tsx
│   │   └── CheckoutWizard.test.tsx
│   ├── services/
│   │   └── agentService.test.ts
│   └── contexts/
│       ├── AuthContext.test.tsx
│       └── CartContext.test.tsx
│
├── property/
│   ├── cart.properties.test.ts         # Cart calculation properties
│   ├── ui.properties.test.ts           # UI rendering properties
│   └── validation.properties.test.ts   # Input validation properties
│
└── integration/
    ├── chat-flow.test.tsx              # Complete user flows
    └── checkout-flow.test.tsx          # Checkout integration
```

### Test Data Generators

**Hypothesis Strategies (Python):**

```python
from hypothesis import strategies as st

# User data
users = st.builds(
    dict,
    email=st.emails(),
    username=st.text(min_size=3, max_size=20, alphabet=st.characters(whitelist_categories=('Lu', 'Ll', 'Nd'))),
    password=st.text(min_size=8, max_size=100)
)

# Products
products = st.builds(
    dict,
    id=st.text(min_size=8, max_size=12, alphabet=st.characters(whitelist_categories=('Lu', 'Nd'))),
    name=st.text(min_size=5, max_size=100),
    price=st.floats(min_value=0.01, max_value=10000.0),
    image=st.from_regex(r'https://[a-z]+\.com/[a-z]+\.jpg'),
    rating=st.floats(min_value=0.0, max_value=5.0) | st.none(),
    inStock=st.booleans()
)

# Cart items
cart_items = st.lists(
    st.builds(
        dict,
        id=st.text(min_size=8, max_size=12),
        name=st.text(min_size=5, max_size=100),
        price=st.floats(min_value=0.01, max_value=1000.0),
        quantity=st.integers(min_value=1, max_value=10),
        image=st.from_regex(r'https://[a-z]+\.com/[a-z]+\.jpg')
    ),
    min_size=0,
    max_size=20
)

# Face landmarks
face_landmarks = st.builds(
    dict,
    left_eye=st.tuples(st.integers(min_value=0, max_value=800), st.integers(min_value=0, max_value=600)),
    right_eye=st.tuples(st.integers(min_value=0, max_value=800), st.integers(min_value=0, max_value=600)),
    nose_bridge=st.tuples(st.integers(min_value=0, max_value=800), st.integers(min_value=0, max_value=600)),
    eye_distance=st.floats(min_value=50.0, max_value=300.0),
    angle=st.floats(min_value=-45.0, max_value=45.0)
)
```

**fast-check Arbitraries (TypeScript):**

```typescript
import * as fc from 'fast-check';

// Products
const productArb = fc.record({
  id: fc.string({ minLength: 8, maxLength: 12 }),
  name: fc.string({ minLength: 5, maxLength: 100 }),
  price: fc.float({ min: 0.01, max: 10000, noNaN: true }),
  image: fc.webUrl(),
  rating: fc.option(fc.float({ min: 0, max: 5 })),
  inStock: fc.boolean()
});

// Cart items
const cartItemArb = fc.record({
  id: fc.string({ minLength: 8, maxLength: 12 }),
  name: fc.string({ minLength: 5, maxLength: 100 }),
  price: fc.float({ min: 0.01, max: 1000, noNaN: true }),
  quantity: fc.integer({ min: 1, max: 10 }),
  image: fc.webUrl()
});

// UI props
const productGridPropsArb = fc.record({
  products: fc.array(productArb, { minLength: 0, maxLength: 50 }),
  columns: fc.integer({ min: 1, max: 4 }),
  showAddToCart: fc.boolean()
});
```

### Mocking Strategy

**External Services to Mock:**
1. **Cymbal Shops** - Mock HTTP responses with sample HTML
2. **Google Gemini API** - Mock AI responses with predefined recommendations
3. **MongoDB** - Use in-memory MongoDB or mock database operations
4. **MediaPipe** - Mock face detection with predefined landmarks
5. **File System** - Mock PDF generation and file operations

**Mock Libraries:**
- Python: `unittest.mock`, `pytest-mock`, `responses` (for HTTP)
- TypeScript: `jest.mock`, `msw` (Mock Service Worker for API)

### Continuous Integration

**CI Pipeline:**
```yaml
# .github/workflows/test.yml
name: Test Suite

on: [push, pull_request]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.10'
      - name: Install dependencies
        run: |
          cd OnlineBoutiqueAgent/ecommerce_agent
          pip install -r requirements.txt
          pip install pytest hypothesis pytest-cov
      - name: Run unit tests
        run: pytest tests/unit --cov
      - name: Run property tests
        run: pytest tests/property --hypothesis-seed=0
      - name: Run integration tests
        run: pytest tests/integration
  
  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Node
        uses: actions/setup-node@v2
        with:
          node-version: '18'
      - name: Install dependencies
        run: |
          cd frontend
          npm install
      - name: Run tests
        run: npm test -- --coverage
```

### Test Coverage Goals

**Minimum Coverage Targets:**
- Overall: 80%
- Critical paths (auth, checkout, cart): 95%
- UI components: 70%
- Error handling: 90%

**Coverage Exclusions:**
- External service integrations (tested via mocks)
- Configuration files
- Type definitions
- Development-only code

### Performance Testing

While not part of correctness properties, performance tests should be run separately:

**Load Testing:**
- Tool: Locust or k6
- Scenarios: 100 concurrent users, 1000 requests/minute
- Endpoints: /chat, /cart/add, /checkout, /virtual-tryon

**Benchmarks:**
- Product search: < 3 seconds
- Virtual try-on: < 2 seconds
- Cart operations: < 500ms
- PDF generation: < 1 second

