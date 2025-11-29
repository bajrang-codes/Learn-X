# 🔧 Why The Program Wasn't Running - Issues & Fixes

## **Issues Found & Fixed**

### **1. ❌ CRITICAL: Wrong Ollama Model Name** ✅ FIXED
- **Location:** All three API routes (`flashcards`, `quiz`, `study-buddy`)
- **Problem:** Code was using `model: 'llama3:latest'` but README specifies `llama3.2:1b`
- **Impact:** API calls would fail with model not found error
- **Fix Applied:** Updated all three API routes to use `llama3.2:1b`

### **2. ❌ Ollama Not Running** 
- **Location:** Your local machine
- **Problem:** All features require Ollama running at `http://localhost:11434`
- **Impact:** All AI-powered features (flashcards, quiz, study buddy) will fail
- **Fix Required:** 
  ```bash
  # Start Ollama service (if not running)
  ollama serve
  ```

### **3. ❌ Missing Model Download**
- **Problem:** Model `llama3.2:1b` must be downloaded locally
- **Fix Required:**
  ```bash
  ollama pull llama3.2:1b
  ```

### **4. ❌ Dependencies Not Installed**
- **Problem:** `node_modules` folder doesn't exist
- **Fix Required:**
  ```bash
  cd nextjs-app
  npm install
  ```

---

## **Steps to Run the Program Successfully**

### **Step 1: Install Ollama** 
Download from [https://ollama.ai](https://ollama.ai)

### **Step 2: Download Required Model**
```bash
ollama pull llama3.2:1b
```

### **Step 3: Start Ollama**
```bash
ollama serve
```
Keep this running in the background (open terminal and leave it)

### **Step 4: Install Dependencies**
```bash
cd nextjs-app
npm install
```

### **Step 5: Start Development Server**
```bash
npm run dev
```

### **Step 6: Open Browser**
Navigate to [http://localhost:3000](http://localhost:3000)

---

## **What Each Feature Does**

| Feature | Requires | API Route |
|---------|----------|-----------|
| **Flashcard Maker** | Ollama + `llama3.2:1b` | `/api/flashcards` |
| **Quiz Generator** | Ollama + `llama3.2:1b` | `/api/quiz` |
| **Study Buddy** | Ollama + `llama3.2:1b` | `/api/study-buddy` |

---

## **Common Errors & Solutions**

### Error: `Failed to get response from Ollama`
**Cause:** Ollama service not running or connection refused
**Solution:** 
1. Make sure Ollama is installed
2. Run `ollama serve` in a separate terminal
3. Wait 5-10 seconds for it to start

### Error: `Model not found`
**Cause:** Model `llama3.2:1b` not downloaded
**Solution:** Run `ollama pull llama3.2:1b`

### Error: `npm command not found`
**Cause:** Node.js not installed or not in PATH
**Solution:** Download Node.js from [nodejs.org](https://nodejs.org)

### Error: `EACCES permission denied`
**Cause:** PowerShell execution policy blocking npm
**Solution:** Already fixed! Run: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

---

## **Files Modified**
✅ `/nextjs-app/app/api/flashcards/route.ts` - Updated model name
✅ `/nextjs-app/app/api/quiz/route.ts` - Updated model name  
✅ `/nextjs-app/app/api/study-buddy/route.ts` - Updated model name

---

**Last Updated:** November 29, 2025
