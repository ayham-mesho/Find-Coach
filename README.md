# Find a Coach - Vue.js Coaching Platform

A full-featured coaching platform built with Vue.js 3, demonstrating advanced Vue ecosystem patterns including Vuex state management, Vue Router navigation, and Firebase real-time database integration.

🔗 **Live Demo:** [ayhammesho.github.io/find-a-coach](https://ayhammesho.github.io/find-a-coach/)

---

## 📋 Overview

Find a Coach is a comprehensive platform connecting individuals with professional coaches across different expertise areas. The application showcases Vue.js 3 Composition API, modular Vuex store architecture, dynamic routing, and real-time data synchronization with Firebase.

### Key Features

✅ **Coach Directory** - Browse coaches by expertise (Frontend, Backend, Career)  
✅ **Dynamic Filtering** - Real-time filter by coaching specialties  
✅ **Coach Registration** - Become a coach with custom profile  
✅ **Contact System** - Send messages to coaches  
✅ **Request Management** - View and manage received coaching requests  
✅ **Firebase Integration** - Real-time data persistence  
✅ **Smart Caching** - Automatic data refresh with timestamp tracking  
✅ **Route Transitions** - Smooth page animations  
✅ **Error Handling** - User-friendly error dialogs  
✅ **Loading States** - Spinner components during async operations

---

## 🎯 Vue.js Capabilities Demonstrated

### Vue 3 Core Features

**Composition API Patterns:**

- Single File Components (SFC)
- Template syntax and directives
- Component composition
- Props and custom events
- Slots and dynamic components
- Lifecycle hooks

**Reactivity System:**

- Reactive data management
- Computed properties
- Watchers
- Two-way data binding

### Vue Router 4

**Advanced Routing:**

- Dynamic route parameters (`:id`)
- Nested routes (children)
- Route props
- Navigation guards
- Programmatic navigation
- 404 handling with catch-all routes
- Route transitions and animations

**Route Configuration:**

```javascript
{
  path: '/coaches/:id',
  component: CoachDetails,
  props: true,
  children: [
    { path: 'contact', component: ContactCoach }
  ]
}
```

### Vuex 4 State Management

**Store Architecture:**

- Modular store structure
- Namespaced modules (coaches, requests)
- Actions for async operations
- Mutations for state changes
- Getters for computed state
- Root state management

**Module Pattern:**

```
store/
├── index.js (root store)
└── modules/
    ├── coaches/
    │   ├── index.js
    │   ├── actions.js
    │   ├── mutations.js
    │   └── getters.js
    └── requests/
        ├── actions.js
        ├── mutations.js
        └── getters.js
```

### Component Architecture

**Reusable UI Components:**

- BaseCard - Container component
- BaseButton - Customizable button with modes
- BaseSpinner - Loading indicator
- BaseDialog - Modal system
- BaseBadge - Label component

**Smart Components:**

- CoachFilter - Dynamic filtering logic
- CoachItem - List item with computed properties
- CoachForm - Multi-field form validation

---

## 🛠️ Tech Stack

### Core Framework

- **Vue.js 3.2** - Progressive JavaScript framework
- **Vue Router 4.1** - Official routing library
- **Vuex 4.0** - State management pattern
- **Vite 3** - Next-generation build tool

### Backend & Database

- **Firebase Realtime Database** - NoSQL cloud database
- **REST API** - HTTP-based data fetching

### Development Tools

- **Vite Plugin Vue** - Vue 3 SFC support
- **GitHub Pages** - Static site deployment

---

## 📁 Project Structure

```
find-a-coach/
├── public/
│   └── favicon.ico
│
├── src/
│   ├── components/
│   │   ├── coaches/
│   │   │   ├── CoachFilter.vue      # Dynamic expertise filter
│   │   │   ├── CoachItem.vue        # Coach card component
│   │   │   └── CoachForm.vue        # Registration form
│   │   │
│   │   ├── layout/
│   │   │   └── TheHeader.vue        # App navigation header
│   │   │
│   │   ├── requests/
│   │   │   └── RequestItem.vue      # Request list item
│   │   │
│   │   └── ui/
│   │       ├── BaseCard.vue         # Container component
│   │       ├── BaseButton.vue       # Reusable button
│   │       ├── BaseSpinner.vue      # Loading spinner
│   │       ├── BaseDialog.vue       # Modal dialog
│   │       └── BaseBadge.vue        # Badge/label
│   │
│   ├── pages/
│   │   ├── coaches/
│   │   │   ├── CoachesList.vue      # Main coach listing
│   │   │   ├── CoachDetails.vue     # Individual coach page
│   │   │   └── CoachRegistration.vue # Become a coach
│   │   │
│   │   ├── requests/
│   │   │   ├── ContactCoach.vue     # Send coaching request
│   │   │   └── RequestsReceived.vue # View requests (coach)
│   │   │
│   │   └── NotFound.vue             # 404 page
│   │
│   ├── store/
│   │   ├── index.js                 # Root Vuex store
│   │   │
│   │   └── modules/
│   │       ├── coaches/
│   │       │   ├── index.js         # Module definition
│   │       │   ├── actions.js       # Async operations
│   │       │   ├── mutations.js     # State mutations
│   │       │   └── getters.js       # Computed state
│   │       │
│   │       └── requests/
│   │           ├── actions.js
│   │           ├── mutations.js
│   │           └── getters.js
│   │
│   ├── App.vue                      # Root component
│   ├── main.js                      # Application entry
│   └── router.js                    # Route configuration
│
├── deploy.sh                        # GitHub Pages deploy script
├── vite.config.js                   # Vite configuration
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 16.0 or higher
- npm or yarn
- Firebase project (for backend)

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/ayhammesho/find-a-coach
cd find-a-coach
```

2. **Install dependencies**

```bash
npm install
```

3. **Configure Firebase**

Update Firebase URLs in:

- `src/store/modules/coaches/actions.js`
- `src/store/modules/requests/actions.js`

Replace with your Firebase Realtime Database URL:

```javascript
const response = await fetch(
  `https://YOUR-PROJECT.firebaseio.com/coaches.json`,
);
```

4. **Run development server**

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

### Build for Production

```bash
npm run build
npm run preview
```

---

## 🎨 Key Implementations

### 1. Modular Vuex Store Architecture

Implemented scalable state management with namespaced modules:

```javascript
// store/index.js
import { createStore } from "vuex";
import coachesModule from "./modules/coaches/index.js";
import requestsModule from "./modules/requests/index.js";

const store = createStore({
  modules: {
    coaches: coachesModule,
    requests: requestsModule,
  },
  state() {
    return {
      userId: "c3",
    };
  },
  getters: {
    userId(state) {
      return state.userId;
    },
  },
});
```

**Module Structure:**

```javascript
// modules/coaches/index.js
import mutations from "./mutations.js";
import actions from "./actions.js";
import getters from "./getters.js";

export default {
  namespaced: true,
  state() {
    return {
      lastFetch: null,
      coaches: [],
    };
  },
  mutations,
  actions,
  getters,
};
```

**Benefits:**

- Clear separation of concerns
- Reusable module patterns
- Easy testing and maintenance
- Scalable architecture

### 2. Firebase Integration with Caching

Smart data fetching with automatic cache invalidation:

```javascript
// store/modules/coaches/actions.js
export default {
  async loadCoaches(context, payload) {
    // Check cache freshness
    if (!payload.forceRefresh && !context.getters.shouldUpdate) {
      return; // Use cached data
    }

    const response = await fetch(
      `https://find-a-coach-6dcf0-default-rtdb.firebaseio.com/coaches.json`,
    );
    const responseData = await response.json();

    if (!response.ok) {
      throw new Error("Failed to fetch coaches");
    }

    // Transform Firebase data
    const coaches = [];
    for (const key in responseData) {
      const coach = {
        id: key,
        firstName: responseData[key].firstName,
        lastName: responseData[key].lastName,
        description: responseData[key].description,
        hourlyRate: responseData[key].hourlyRate,
        areas: responseData[key].areas,
      };
      coaches.push(coach);
    }

    context.commit("setCoaches", coaches);
    context.commit("setFetchTimestamp");
  },

  async registerCoach(context, data) {
    const userId = context.rootGetters.userId;
    const coachData = {
      firstName: data.first,
      lastName: data.last,
      description: data.desc,
      hourlyRate: data.rate,
      areas: data.areas,
    };

    const response = await fetch(
      `https://find-coach-vue-117f8-default-rtdb.firebaseio.com/coaches/${userId}.json`,
      {
        method: "PUT",
        body: JSON.stringify(coachData),
      },
    );

    if (!response.ok) {
      throw new Error("Failed to register coach");
    }

    context.commit("registerCoach", { ...coachData, id: userId });
  },
};
```

**Cache Strategy:**

```javascript
// getters.js
shouldUpdate(state) {
  const lastFetch = state.lastFetch;
  if (!lastFetch) {
    return true;
  }
  const currentTimeStamp = new Date().getTime();
  return (currentTimeStamp - lastFetch) / 1000 > 60; // 1 minute
}
```

### 3. Dynamic Routing with Nested Routes

Advanced routing configuration with child routes:

```javascript
// router.js
import { createRouter, createWebHistory } from "vue-router";

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: "/", redirect: "/coaches" },
    { path: "/coaches", component: CoachesList },
    {
      path: "/coaches/:id",
      component: CoachDetails,
      props: true, // Pass route params as props
      children: [{ path: "contact", component: ContactCoach }],
    },
    { path: "/register", component: CoachRegistration },
    { path: "/requests", component: RequestsReceived },
    { path: "/:notFound(.*)", component: NotFound },
  ],
});
```

**Route Transitions:**

```vue
<!-- App.vue -->
<router-view v-slot="slotProps">
  <transition name="route" mode="out-in">
    <component :is="slotProps.Component"></component>
  </transition>
</router-view>

<style>
.route-enter-from {
  opacity: 0;
  transform: translateY(-30px);
}

.route-leave-to {
  opacity: 0;
  transform: translateY(30px);
}

.route-enter-active,
.route-leave-active {
  transition: all 0.3s ease;
}
</style>
```

### 4. Reusable Component Library

Built custom UI components with props and slots:

```vue
<!-- BaseButton.vue -->
<template>
  <button v-if="!link" :class="mode">
    <slot></slot>
  </button>
  <router-link v-else :to="to" :class="mode">
    <slot></slot>
  </router-link>
</template>

<script>
export default {
  props: {
    mode: {
      type: String,
      required: false,
      default: null,
    },
    link: {
      type: Boolean,
      required: false,
      default: false,
    },
    to: {
      type: String,
      required: false,
      default: "/",
    },
  },
};
</script>
```

**Usage:**

```vue
<base-button mode="outline" @click="refresh">Refresh</base-button>
<base-button link to="/register">Register</base-button>
```

### 5. Dynamic Filtering System

Implemented real-time coach filtering with computed properties:

```vue
<!-- CoachesList.vue -->
<script>
export default {
  data() {
    return {
      activeFilters: {
        frontend: true,
        backend: true,
        career: true,
      },
    };
  },
  computed: {
    filteredCoaches() {
      const coaches = this.$store.getters["coaches/coaches"];
      return coaches.filter((coach) => {
        if (this.activeFilters.frontend && coach.areas.includes("frontend")) {
          return true;
        }
        if (this.activeFilters.backend && coach.areas.includes("backend")) {
          return true;
        }
        if (this.activeFilters.career && coach.areas.includes("career")) {
          return true;
        }
        return false;
      });
    },
    hasCoaches() {
      return !this.isLoading && this.$store.getters["coaches/hasCoaches"];
    },
  },
  methods: {
    setFilters(updatedFilters) {
      this.activeFilters = updatedFilters;
    },
  },
};
</script>
```

### 6. Error Handling with Dialog System

User-friendly error management:

```vue
<template>
  <base-dialog :show="!!error" title="An error occurred!" @close="handleError">
    <p>{{ error }}</p>
  </base-dialog>
</template>

<script>
export default {
  data() {
    return {
      error: null,
    };
  },
  methods: {
    async loadCoaches(forceRefresh = false) {
      this.isLoading = true;
      try {
        await this.$store.dispatch("coaches/loadCoaches", {
          forceRefresh: forceRefresh,
        });
      } catch (error) {
        this.error = error.message || "Something went wrong!";
      }
      this.isLoading = false;
    },
    handleError() {
      this.error = null;
    },
  },
};
</script>
```

---

## 🌐 Deployment

### GitHub Pages

The application is deployed using GitHub Pages with automated deployment script.

**Deployment Script:**

```bash
#!/usr/bin/env sh

# Build the application
npm run build

# Navigate to build output
cd dist

# Create git repository
git init
git add -A
git commit -m 'deploy'

# Deploy to gh-pages branch
git push -f git@github.com:ayhammesho/find-a-coach.git main:gh-pages

cd -
```

**Deploy Command:**

```bash
npm run deploy
```

**Base Configuration:**

```javascript
// vite.config.js
export default {
  base: "/find-a-coach/",
  // ...
};
```

---

## 💡 Vue.js Patterns Demonstrated

### Component Communication

**Props Down:**

```vue
<coach-item
  :id="coach.id"
  :first-name="coach.firstName"
  :last-name="coach.lastName"
  :rate="coach.hourlyRate"
  :areas="coach.areas"
></coach-item>
```

**Events Up:**

```vue
<coach-filter @change-filter="setFilters"></coach-filter>
```

**Vuex for Global State:**

```javascript
// Access state
this.$store.getters["coaches/coaches"];

// Dispatch actions
this.$store.dispatch("coaches/loadCoaches");

// Commit mutations
this.$store.commit("coaches/setCoaches", coaches);
```

### Computed Properties & Watchers

```javascript
computed: {
  filteredCoaches() {
    return this.$store.getters['coaches/coaches'].filter(coach => {
      // Filter logic
    });
  },
  isCoach() {
    return this.$store.getters['coaches/isCoach'];
  }
}
```

### Lifecycle Hooks

```javascript
created() {
  this.loadCoaches();
}
```

### Template Directives

```vue
<div v-if="isLoading">
  <base-spinner></base-spinner>
</div>

<ul v-else-if="hasCoaches">
  <coach-item v-for="coach in filteredCoaches" :key="coach.id">
  </coach-item>
</ul>

<h3 v-else>No coaches found</h3>
```

---

## 🎯 Technical Highlights

### Vue 3 Advantages Utilized

**Composition API Ready:**

- While using Options API, architecture supports migration
- Modular logic organization
- Clear separation of concerns

**Performance Optimizations:**

- Smart caching with timestamps
- Computed property memoization
- Conditional data fetching
- Component lazy loading potential

**Developer Experience:**

- Vite for instant HMR
- Clear error messages
- Type-safe routing with props
- Reusable component patterns

### State Management Best Practices

**Module Separation:**

- Each feature has its own module
- Clear boundaries between concerns
- Easy to test and maintain

**Action Pattern:**

- All async operations in actions
- Consistent error handling
- Proper mutation commits

**Getter Pattern:**

- Computed derived state
- Reusable across components
- Memoized for performance

---

## 🔮 Future Enhancements

Potential improvements for the platform:

- [ ] **Authentication** - User login with Firebase Auth
- [ ] **Real-time Messaging** - Live chat between users and coaches
- [ ] **Payment Integration** - Stripe for booking payments
- [ ] **Rating System** - Coach reviews and ratings
- [ ] **Search** - Full-text search for coaches
- [ ] **Advanced Filters** - Price range, availability, location
- [ ] **Calendar Integration** - Scheduling system
- [ ] **Notifications** - Email/push notifications for requests
- [ ] **Profile Photos** - Image upload with Firebase Storage
- [ ] **TypeScript** - Full type safety
- [ ] **Testing** - Unit tests with Vitest
- [ ] **Analytics** - Track user interactions

---

## 📊 Skills Demonstrated

### Vue.js Ecosystem Mastery

✅ **Vue 3 Core** - Components, directives, lifecycle  
✅ **Vue Router 4** - Dynamic routing, nested routes, transitions  
✅ **Vuex 4** - Modular stores, actions, mutations, getters  
✅ **Composition API** - Ready for migration  
✅ **SFC** - Single File Component architecture

### Advanced Patterns

✅ **State Management** - Centralized store with modules  
✅ **Async Operations** - Firebase integration  
✅ **Caching Strategy** - Timestamp-based invalidation  
✅ **Error Handling** - User-friendly error dialogs  
✅ **Loading States** - Smooth UX during data fetching  
✅ **Dynamic Filtering** - Real-time computed filtering  
✅ **Component Library** - Reusable UI components

### Professional Practices

✅ **Modular Architecture** - Clear separation of concerns  
✅ **Code Organization** - Feature-based structure  
✅ **Deployment** - GitHub Pages with automation  
✅ **Version Control** - Git workflow  
✅ **Build Optimization** - Vite production builds

---

## 👤 Author

**Ayham Mesho**  
Full-Stack Developer | Vue.js Specialist

- **Portfolio:** [ayhammesho.com](https://www.ayhammesho.com)
- **LinkedIn:** [linkedin.com/in/ayhammesho](https://www.linkedin.com/in/ayhammesho/)
- **GitHub:** [github.com/ayhammesho](https://github.com/ayhammesho)
- **Email:** ayham.mesho.dev@gmail.com

---

## 🙏 Acknowledgments

- **Vue.js Team** - For the excellent framework
- **Firebase** - For real-time database service
- **Vite** - For blazing-fast build tool
- **GitHub Pages** - For free static hosting

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🌟 Project Significance

**Why This Project Matters:**

**Vue.js Capability Showcase:**

- Demonstrates proficiency with Vue 3, Vue Router, and Vuex
- Shows ability to work with multiple JavaScript frameworks (React + Vue)
- Proves adaptability across different frontend ecosystems

**Technical Achievement:**

- Complete application with CRUD operations
- Real-time data synchronization with Firebase
- Production deployment with automated scripts
- Professional component architecture

**Professional Value:**

- Framework-agnostic developer
- Can work in Vue-based projects/teams
- Understands state management patterns across libraries
- Applies best practices regardless of framework

---

**Built With:** Vue.js 3, Vuex 4, Vue Router 4, Firebase, Vite

**Deployed:** [GitHub Pages](https://ayhammesho.github.io/find-a-coach/)

---

> "Great developers aren't limited to one framework. This project proves I can deliver quality applications in React, Vue, or any modern JavaScript framework."

A comprehensive Vue.js application demonstrating framework mastery, state management expertise, and production deployment skills.
