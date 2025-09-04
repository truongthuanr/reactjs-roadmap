# 📌 ReactJS Roadmap & Checklist

## 🟢 Giai đoạn 1: Nền tảng
- [ ] Ôn chắc **HTML** (semantic tags, forms, media)  
- [ ] Ôn chắc **CSS** (flexbox, grid, responsive, animations)  
- [ ] Thành thạo **JavaScript ES6+**  
  - [ ] Arrow function, Destructuring, Template literals  
  - [ ] Promise, async/await  
  - [ ] Array methods (`map`, `filter`, `reduce`)  
- [ ] Cài đặt **Node.js + npm/yarn**  

---

## 🟡 Giai đoạn 2: React Core
- [ ] Hiểu **JSX** và Virtual DOM  
- [ ] Nắm vững **Function Components**  
- [ ] Truyền dữ liệu bằng **Props**  
- [ ] Quản lý state bằng **useState**  
- [ ] Side effects với **useEffect**  
- [ ] Event handling (onClick, onChange, …)  
- [ ] Conditional rendering (`if`, `&&`, `?:`)  
- [ ] Render list với `.map()` và key  

---

## 🟠 Giai đoạn 3: React nâng cao
- [ ] Hooks nâng cao: `useContext`, `useReducer`, `useRef`  
- [ ] Viết **Custom Hooks**  
- [ ] Routing với **React Router v6+**  
- [ ] Controlled vs Uncontrolled Forms  
- [ ] **Performance optimization**  
  - [ ] `React.memo`  
  - [ ] `useCallback`, `useMemo`  
  - [ ] Lazy loading (`React.lazy`, `Suspense`)  
- [ ] **Error boundaries**  

---

## 🔵 Giai đoạn 4: State Management
- [ ] Context API  
- [ ] Redux Toolkit (cơ bản → nâng cao)  
- [ ] Thử **Zustand** hoặc **Recoil**  
- [ ] React Query / TanStack Query  

---

## 🟣 Giai đoạn 5: Hệ sinh thái
- [ ] UI Libraries: Material UI, TailwindCSS, Ant Design  
- [ ] Form handling: React Hook Form / Formik  
- [ ] Validation với Yup / Zod  
- [ ] Data fetching: Axios, Fetch API  
- [ ] GraphQL (Apollo Client)  

---

## 🔴 Giai đoạn 6: Testing & Best Practices
- [ ] Unit test với **Jest**  
- [ ] Component test với **React Testing Library**  
- [ ] E2E test với **Cypress / Playwright**  
- [ ] Thiết kế **folder structure chuẩn**  
- [ ] Áp dụng Clean Code  
- [ ] Cấu hình ESLint + Prettier  

---

## ⚫ Giai đoạn 7: Nâng cao & Production
- [ ] Học **Next.js** (SSR, SSG, ISR)  
- [ ] Authentication: JWT, OAuth  
- [ ] Deploy: Vercel / Netlify / Docker  
- [ ] TypeScript với React  
- [ ] Optimize performance với React Profiler & Bundle analyzer  

---

## 🎯 Lộ trình tổng quan (Mermaid diagram)

```mermaid
flowchart TD
  A[HTML, CSS, JS] --> B[React Core]
  B --> C[Hooks nâng cao + Router]
  C --> D[State management]
  D --> E[UI + Forms + Data fetching]
  E --> F[Testing + Best Practices]
  F --> G[Next.js + Auth + Deploy + TS]
