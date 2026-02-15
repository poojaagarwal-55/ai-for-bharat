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

