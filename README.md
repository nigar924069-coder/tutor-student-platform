# tutor-student-platform
 
1. server/index.ts 
 
import express from "express"; import cors from "cors"; import bodyParser from "body-parser"; 
 
import tutorRoutes from "./routes/tutors"; import studentRoutes from "./routes/students"; import subjectRoutes from "./routes/subjects"; import sessionRoutes from "./routes/sessions"; import reviewRoutes from "./routes/reviews"; import dashboardRoutes from "./routes/dashboard"; 
 
const app = express(); 
 
// middleware app.use(cors()); app.use(bodyParser.json()); 
 //routes 
app.use("/api/tutors", tutorRoutes); app.use("/api/students", studentRoutes); app.use("/api/subjects", subjectRoutes); app.use("/api/sessions", sessionRoutes); app.use("/api/reviews", reviewRoutes); app.use("/api/dashboard", dashboardRoutes); 
 
// health check 
app.get("/api/healthz", (req, res) => {   res.json({ status: "ok" }); 
}); 
// server start app.listen(5000, () => { 
  console.log("Server running on http://localhost:5000"); 
}); 
 
 
  2. routes/tutors.ts 
 
import { Router } from "express"; 
 
const router = Router(); 
 
let tutors: any[] = []; 
 
// get all tutors router.get("/", (req, res) => {   res.json(tutors); 
}); 
 
// create tutor 
router.post("/", (req, res) => {   const tutor = {     id: tutors.length + 1,     ...req.body,     rating: 0, 
  };  
  tutors.push(tutor);   res.status(201).json(tutor); 
}); 
 
// get tutor by id 
router.get("/:id", (req, res) => { 
  const tutor = tutors.find(t => t.id == req.params.id); 
 
  if (!tutor) { 
    return res.status(404).json({ error: "Not found" }); 
  }  
  res.json(tutor); 
}); 
 
// update tutor 
router.put("/:id", (req, res) => { 
  const index = tutors.findIndex(t => t.id == req.params.id);    tutors[index] = {     ...tutors[index], 
    ...req.body, 
  };  
  res.json(tutors[index]); 
});  
export default router; 
 
 
3.	routes/students.ts 
 
import { Router } from "express"; 
 
const router = Router(); 
 
let students: any[] = [];  
// get all students router.get("/", (req, res) => {   res.json(students); 
}); 
 // create student router.post("/", (req, res) => {   const student = {     id: students.length + 1, 
    ...req.body, 
  };    students.push(student);   res.status(201).json(student); 
});  
export default router; 
 
 
 
4.	routes/subjects.ts 
 
  
import { Router } from "express"; 
 const router = Router(); let subjects: any[] = [];  
// get all subjects router.get("/", (req, res) => {   res.json(subjects); 
}); 
 // create subject router.post("/", (req, res) => {   const subject = {     id: subjects.length + 1, 
    ...req.body, 
  };    subjects.push(subject);   res.status(201).json(subject); 
});  
export default router; 
 
 
5.	routes/sessions.ts 
 
 
import { Router } from "express"; 
 
const router = Router(); 
 
let sessions: any[] = [];  
// get all sessions router.get("/", (req, res) => {   res.json(sessions); 
}); 
 // create session router.post("/", (req, res) => {   const session = {     id: sessions.length + 1,     status: "pending", 
    ...req.body, 
  };    sessions.push(session);   res.status(201).json(session); }); 
 
// update session status router.patch("/:id", (req, res) => { 
  const session = sessions.find(s => s.id == req.params.id); 
 
  if (!session) { 
    return res.status(404).json({ error: "Not found" }); 
  }  
  session.status = req.body.status;   res.json(session); 
});  
export default router; 
6.	routes/reviews.ts 
 
import { Router } from "express"; 
 
const router = Router(); 
 
let reviews: any[] = []; 
 
// get all reviews router.get("/", (req, res) => {   res.json(reviews); 
}); 
 
// create review 
router.post("/", (req, res) => {   const review = {     id: reviews.length + 1, 
    ...req.body, 
  };  
  reviews.push(review);   res.status(201).json(review); 
});  
export default router; 
 
 
7.	routes/dashboard.ts 
 
 
import { Router } from "express"; 
 
const router = Router(); 
 
// dashboard summary router.get("/summary", (req, res) => {   res.json({     tutors: 7,     students: 3,     sessions: 5,     rating: 4.6, 
  }); }); export default router; 
8.	package.json 
 
{ 
  "name": "tutor-match", 
  "version": "1.0.0", 
  "scripts": { 
    "dev": "ts-node server/index.ts" 
  }, 
  "dependencies": { 
    "express": "^4.18.2", 
    "cors": "^2.8.5", 
    "body-parser": "^1.20.2" 
  } 
} 
 
