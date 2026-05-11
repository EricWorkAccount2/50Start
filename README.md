# 🎥 Assignment 5

| 🌐 Demo                                                                                                   | ⚛️ Starter Code                                                                            |
| :-------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- |
| **1. Open the Demo**<br>Open the `assign5/demo` folder in VS Code.                                        | **1. Open the Starter**<br>Open the `assign5/starter` folder in VS Code.                   |
| **2. Launch Live Server**<br>Click **Go Live** (bottom-right). (Note: Close all files before clicking!)   | **2. Install Extensions**<br>Install all recommended extensions when prompted.             |
| **3. Configure API**<br>Enter your TMDB API key in the browser prompt, click **Set Key**, then **Enter**. | **3. Install Dependencies**<br>Run `npm install` in your terminal.                         |
| **4. Observe**<br>Use this as your "North Star" for UI behavior and routing.                              | **4. Environment Setup**<br>Create a `.env` file in the root and add: `VITE_TMDB_API_KEY=` |
|                                                                                                           | **5. Run Dev Server**<br>Run `npm run dev` to start coding.                                |

## 📦 Project Structure

The starter kit is organized into a scalable architecture. Understanding this "blueprint" will help you navigate the codebase:

- **`src/context`** & **`src/hooks`**: Global state and data fetching logic.
- **`src/layouts`** & **`src/views`**: Structural wrappers and page-level components.
- **`src/core`**: The "DNA" of the app (**Types**, **Constants**, and **Utils**).
- **`src/components`**: Reusable UI atoms.

## 💡 Expert Insights

- **Leverage TypeScript**: Use the provided interfaces in `src/core/types` to get full **IntelliSense**. This is the best way to avoid "undefined" property errors.
- **Stage Your Build**: Don't build the whole app at once. Use the **Demo** to see how a single feature works, then implement that logic in your starter.
- **Auto-Format**: If you see linting errors or messy code, run:
  ```bash
  npm run format
  ```
- **Routing Logic**: Pay close attention to the browser URLs in the **Demo**. Matching that structure is key to a successful implementation.

## 🎇 Success Checklist

- [ ] Dependencies installed via `npm install`.
- [ ] `.env` file created with valid `VITE_` prefix.
- [ ] Development server running without console errors.
- [ ] Feature parity achieved with the **Reference Demo**.

> [!NOTE]  
> You are **not** required to use this starter code, but it provides the necessary hooks and types to accelerate your development.

**Happy coding! 🚀**
