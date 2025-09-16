import React, { useState } from "react";
import { BrowserRouter as Router, Routes, Route, Link, useNavigate, useParams } from "react-router-dom";

// Single-file React + Tailwind demo app
// Default export is App component

const sampleDiseases = [
  {
    id: "dengue",
    title: "Dengue",
    category: "Infectious",
    overview:
      "Dengue is a mosquito-borne viral infection that causes flu-like illness and, occasionally, develops into a potentially lethal complication called severe dengue.",
    symptoms: ["High fever", "Severe headache", "Pain behind the eyes", "Joint and muscle pain", "Rash"],
    prevention: [
      "Avoid mosquito bites (nets, repellents)",
      "Remove standing water around homes",
      "Wear long sleeves and pants during peak mosquito hours",
    ],
    treatment: "No specific antiviral treatment. Supportive care, hydration and medical attention when severe.",
    myths: [
      { myth: "Dengue is spread by person-to-person contact.", fact: "False — dengue spreads through infected mosquitoes." },
    ],
  },
  {
    id: "diabetes",
    title: "Diabetes",
    category: "Lifestyle",
    overview:
      "Diabetes is a chronic condition that affects how your body turns food into energy. The most common forms are Type 1 and Type 2.",
    symptoms: ["Increased thirst", "Frequent urination", "Extreme hunger", "Fatigue"],
    prevention: ["Healthy diet", "Regular physical activity", "Maintain healthy weight"],
    treatment: "Lifestyle modification, medications and regular monitoring as advised by health professionals.",
    myths: [
      { myth: "Eating sugar causes diabetes instantly.", fact: "False — diabetes is multi-factorial; diet is one of several risk factors." },
    ],
  },
];

function TopNav() {
  return (
    <header className="bg-white shadow-sm sticky top-0 z-30">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex justify-between items-center h-16">
          <div className="flex items-center gap-4">
            <div className="flex-shrink-0">
              <div className="rounded-full bg-blue-600 text-white w-10 h-10 flex items-center justify-center font-bold">H</div>
            </div>
            <Link to="/" className="text-xl font-semibold text-gray-800">HealthAware AI</Link>
          </div>

          <nav className="hidden md:flex items-center gap-6 text-gray-600">
            <Link to="/" className="hover:text-blue-600">Home</Link>
            <Link to="/library" className="hover:text-blue-600">Disease Library</Link>
            <Link to="/chat" className="hover:text-blue-600">Chatbot</Link>
            <Link to="/quizzes" className="hover:text-blue-600">Quizzes</Link>
            <Link to="/about" className="hover:text-blue-600">About Us</Link>
            <Link to="/contact" className="hover:text-blue-600">Contact</Link>
          </nav>

          <div className="md:hidden">
            <MobileMenu />
          </div>
        </div>
      </div>
    </header>
  );
}

function MobileMenu() {
  const [open, setOpen] = useState(false);
  return (
    <div className="relative">
      <button onClick={() => setOpen(!open)} className="p-2 rounded-md bg-gray-100">
        ☰
      </button>
      {open && (
        <div className="absolute right-0 mt-2 w-48 bg-white rounded-md shadow-lg py-2">
          <Link to="/" className="block px-4 py-2 hover:bg-gray-50" onClick={() => setOpen(false)}>Home</Link>
          <Link to="/library" className="block px-4 py-2 hover:bg-gray-50" onClick={() => setOpen(false)}>Disease Library</Link>
          <Link to="/chat" className="block px-4 py-2 hover:bg-gray-50" onClick={() => setOpen(false)}>Chatbot</Link>
          <Link to="/quizzes" className="block px-4 py-2 hover:bg-gray-50" onClick={() => setOpen(false)}>Quizzes</Link>
          <Link to="/about" className="block px-4 py-2 hover:bg-gray-50" onClick={() => setOpen(false)}>About</Link>
          <Link to="/contact" className="block px-4 py-2 hover:bg-gray-50" onClick={() => setOpen(false)}>Contact</Link>
        </div>
      )}
    </div>
  );
}

function Hero() {
  const navigate = useNavigate();
  return (
    <section className="bg-gradient-to-r from-blue-50 to-white">
      <div className="max-w-7xl mx-auto py-16 px-4 sm:px-6 lg:px-8">
        <div className="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
          <div>
            <h1 className="text-3xl sm:text-4xl font-extrabold text-gray-900">Your AI Health Companion for Trusted Disease Awareness</h1>
            <p className="mt-4 text-gray-700">Get reliable health information, check symptoms, and learn preventive care tips – anytime, anywhere.</p>

            <div className="mt-6 flex gap-3">
              <button onClick={() => navigate('/chat')} className="px-4 py-2 bg-blue-600 text-white rounded-md shadow-sm hover:bg-blue-700">Start Chat</button>
              <button onClick={() => navigate('/library')} className="px-4 py-2 border border-gray-300 rounded-md hover:bg-gray-50">Explore Diseases</button>
            </div>

            <div className="mt-6 grid grid-cols-2 gap-2 text-sm text-gray-600">
              <div className="flex items-start gap-2"><span>✅</span><span>AI Chatbot for Queries</span></div>
              <div className="flex items-start gap-2"><span>✅</span><span>Verified Health Information</span></div>
              <div className="flex items-start gap-2"><span>✅</span><span>Multi-Language Support</span></div>
              <div className="flex items-start gap-2"><span>✅</span><span>Emergency First-Aid Guidance</span></div>
            </div>
          </div>

          <div className="bg-white rounded-lg shadow p-6">
            <h3 className="font-semibold text-gray-800">Awareness Spotlight</h3>
            <p className="mt-2 text-gray-600">It's Dengue Season — Learn how to protect yourself.</p>
            <Link to="/library/dengue" className="inline-block mt-4 px-3 py-2 bg-green-600 text-white rounded-md">Read More</Link>
          </div>
        </div>
      </div>
    </section>
  );
}

function Home() {
  return (
    <main>
      <Hero />

      <div className="max-w-7xl mx-auto py-10 px-4 sm:px-6 lg:px-8">
        <section className="mb-8">
          <h2 className="text-2xl font-semibold">Disease Categories</h2>
          <div className="mt-4 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <CategoryCard emoji="🦠" title="Infectious Diseases" link="/library" />
            <CategoryCard emoji="❤️" title="Lifestyle Diseases" link="/library" />
            <CategoryCard emoji="🧠" title="Mental Health" link="/library" />
            <CategoryCard emoji="🍼" title="Child Health" link="/library" />
          </div>
        </section>

        <section>
          <h2 className="text-2xl font-semibold">Interactive</h2>
          <div className="mt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div className="p-4 bg-white rounded shadow">
              <h3 className="font-medium">Quizzes</h3>
              <p className="mt-2 text-sm text-gray-600">Test your knowledge on common diseases.</p>
              <Link to="/quizzes" className="mt-4 inline-block px-3 py-2 bg-blue-600 text-white rounded-md">Try a Quiz</Link>
            </div>
            <div className="p-4 bg-white rounded shadow">
              <h3 className="font-medium">Emergency Help</h3>
              <p className="mt-2 text-sm text-gray-600">Quick first-aid steps for common emergencies.</p>
              <Link to="/emergency" className="mt-4 inline-block px-3 py-2 bg-red-600 text-white rounded-md">Open Guide</Link>
            </div>
          </div>
        </section>
      </div>
    </main>
  );
}

function CategoryCard({ emoji, title, link }) {
  return (
    <Link to={link} className="p-4 bg-white rounded shadow flex items-center gap-4 hover:shadow-md">
      <div className="text-3xl">{emoji}</div>
      <div>
        <div className="font-semibold">{title}</div>
        <div className="text-sm text-gray-500">Explore articles, symptoms and prevention</div>
      </div>
    </Link>
  );
}

function ChatbotPage() {
  const [messages, setMessages] = useState([
    { from: "bot", text: "Hi — I'm HealthAware. I can provide disease awareness info and first-aid guidance. How can I help today?" },
  ]);
  const [input, setInput] = useState("");

  function sendMessage() {
    if (!input.trim()) return;
    const userMsg = { from: "user", text: input };
    setMessages((m) => [...m, userMsg]);

    // Simple rule-based mock response (replace with AI API)
    const lower = input.toLowerCase();
    let botResp = "I'm sorry — I don't have an answer for that yet. Try asking about symptoms or prevention.";
    if (lower.includes("fever") || lower.includes("cough")) {
      botResp = "For fever and cough, rest, stay hydrated, and seek medical care if symptoms worsen. This is educational, not a diagnosis.";
    }
    if (lower.includes("dengue")) {
      botResp = "Dengue: Watch for high fever, severe headache, pain behind the eyes. Avoid mosquito bites and seek medical attention if warning signs occur.";
    }

    setTimeout(() => setMessages((m) => [...m, { from: "bot", text: botResp }]), 800);
    setInput("");
  }

  return (
    <div className="max-w-4xl mx-auto py-8 px-4 sm:px-6 lg:px-8">
      <h1 className="text-2xl font-semibold mb-4">AI Chatbot</h1>
      <div className="grid grid-cols-1 md:grid-cols-4 gap-6">
        <div className="md:col-span-3 bg-white p-4 rounded shadow flex flex-col">
          <div className="flex-1 overflow-auto h-80 space-y-3 mb-4">
            {messages.map((m, i) => (
              <div key={i} className={m.from === "user" ? "text-right" : "text-left"}>
                <div className={`inline-block p-2 rounded ${m.from === "user" ? "bg-blue-600 text-white" : "bg-gray-100 text-gray-800"}`}>{m.text}</div>
              </div>
            ))}
          </div>

          <div className="flex gap-2">
            <input
              value={input}
              onChange={(e) => setInput(e.target.value)}
              onKeyDown={(e) => e.key === 'Enter' && sendMessage()}
              placeholder="Type your question (e.g., 'What are dengue symptoms?')"
              className="flex-1 px-4 py-2 border rounded"
            />
            <button onClick={sendMessage} className="px-4 py-2 bg-blue-600 text-white rounded">Send</button>
          </div>
        </div>

        <aside className="bg-white p-4 rounded shadow">
          <h3 className="font-medium">Quick Health Tips</h3>
          <ul className="mt-2 text-sm text-gray-600 space-y-2">
            <li>✔️ Stay hydrated</li>
            <li>✔️ Get vaccinated when eligible</li>
            <li>✔️ Use mosquito nets in high-risk areas</li>
          </ul>

          <div className="mt-4">
            <h4 className="font-medium">Emergency Numbers</h4>
            <div className="text-sm text-gray-600 mt-2">Ambulance: 102<br/>Health Helpline: 104</div>
          </div>
        </aside>
      </div>
    </div>
  );
}

function Library() {
  const [query, setQuery] = useState("");
  const navigate = useNavigate();
  const results = sampleDiseases.filter((d) => d.title.toLowerCase().includes(query.toLowerCase()));

  return (
    <div className="max-w-6xl mx-auto py-8 px-4 sm:px-6 lg:px-8">
      <h1 className="text-2xl font-semibold mb-4">Disease Awareness Library</h1>
      <div className="mb-4 flex gap-2">
        <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Search by disease name" className="flex-1 px-4 py-2 border rounded" />
        <button onClick={() => setQuery('')} className="px-3 py-2 border rounded">Clear</button>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        {results.map((d) => (
          <div key={d.id} className="p-4 bg-white rounded shadow">
            <h3 className="font-semibold">{d.title}</h3>
            <p className="text-sm text-gray-600 mt-2">{d.overview.substring(0, 120)}...</p>
            <div className="mt-4 flex gap-2">
              <Link to={`/library/${d.id}`} className="px-3 py-2 bg-blue-600 text-white rounded">Read</Link>
              <button onClick={() => navigate(`/chat`)} className="px-3 py-2 border rounded">Ask Chatbot</button>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

function DiseaseDetail() {
  const { id } = useParams();
  const disease = sampleDiseases.find((d) => d.id === id);
  if (!disease) return <div className="p-8">Disease not found.</div>;

  return (
    <div className="max-w-4xl mx-auto py-8 px-4 sm:px-6 lg:px-8">
      <h1 className="text-2xl font-semibold">{disease.title}</h1>
      <p className="mt-2 text-gray-700">{disease.overview}</p>

      <section className="mt-6 bg-white p-4 rounded shadow">
        <h3 className="font-semibold">Symptoms</h3>
        <ul className="mt-2 list-disc ml-5 text-gray-600">
          {disease.symptoms.map((s, i) => <li key={i}>{s}</li>)}
        </ul>

        <h3 className="font-semibold mt-4">Prevention</h3>
        <ul className="mt-2 list-disc ml-5 text-gray-600">
          {disease.prevention.map((p, i) => <li key={i}>{p}</li>)}
        </ul>

        <h3 className="font-semibold mt-4">Treatment (General)</h3>
        <p className="mt-2 text-gray-600">{disease.treatment}</p>

        <h3 className="font-semibold mt-4">Myths vs Facts</h3>
        <div className="mt-2 space-y-2">
          {disease.myths.map((m, i) => (
            <div key={i} className="p-3 bg-gray-50 rounded">
              <div className="text-sm text-red-600 font-medium">Myth: {m.myth}</div>
              <div className="text-sm text-green-700">Fact: {m.fact}</div>
            </div>
          ))}
        </div>
      </section>
    </div>
  );
}

function Quizzes() {
  // Simple static quiz example
  const [score, setScore] = useState(null);
  const questions = [
    { q: "Dengue is spread by mosquitoes.", a: true },
    { q: "Eating sugar directly causes diabetes.", a: false },
  ];
  const [answers, setAnswers] = useState({});

  function submit() {
    let s = 0;
    questions.forEach((q, i) => {
      if ((answers[i] === 'true') === q.a) s += 1;
    });
    setScore(s);
  }

  return (
    <div className="max-w-3xl mx-auto py-8 px-4 sm:px-6 lg:px-8">
      <h1 className="text-2xl font-semibold mb-4">Quizzes</h1>
      <div className="bg-white p-4 rounded shadow">
        {questions.map((ques, i) => (
          <div key={i} className="mt-3">
            <div className="font-medium">{i + 1}. {ques.q}</div>
            <div className="mt-2 flex gap-3">
              <label className="flex items-center gap-2"><input type="radio" name={`q${i}`} onChange={() => setAnswers({...answers, [i]: 'true'})} /> True</label>
              <label className="flex items-center gap-2"><input type="radio" name={`q${i}`} onChange={() => setAnswers({...answers, [i]: 'false'})} /> False</label>
            </div>
          </div>
        ))}

        <div className="mt-4">
          <button onClick={submit} className="px-4 py-2 bg-blue-600 text-white rounded">Submit</button>
        </div>

        {score !== null && <div className="mt-4">Your score: {score} / {questions.length}</div>}
      </div>
    </div>
  );
}

function Emergency() {
  const guides = [
    { title: 'Heart Attack', steps: ['Call emergency services', 'Keep the person calm and seated', 'Administer aspirin if not allergic and advised by local protocols'] },
    { title: 'Snakebite', steps: ['Keep the person calm', 'Immobilize the bitten limb', 'Do not apply a tourniquet or try to suck venom'] },
  ];

  return (
    <div className="max-w-4xl mx-auto py-8 px-4 sm:px-6 lg:px-8">
      <h1 className="text-2xl font-semibold mb-4">Emergency First-Aid Guides</h1>
      <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
        {guides.map((g, i) => (
          <div key={i} className="p-4 bg-white rounded shadow">
            <h3 className="font-semibold">{g.title}</h3>
            <ol className="mt-2 list-decimal ml-5 text-gray-600">
              {g.steps.map((s, idx) => <li key={idx}>{s}</li>)}
            </ol>
          </div>
        ))}
      </div>
    </div>
  );
}

function About() {
  return (
    <div className="max-w-4xl mx-auto py-8 px-4 sm:px-6 lg:px-8">
      <h1 className="text-2xl font-semibold mb-4">About Us</h1>
      <p className="text-gray-700">HealthAware AI is a prototype public health chatbot focused on spreading reliable disease awareness and preventing misinformation. This site is educational and not a substitute for professional medical advice.</p>
      <h3 className="mt-6 font-semibold">Team</h3>
      <ul className="mt-2 text-gray-600">
        <li>Developers · Health experts · Advisors</li>
      </ul>
    </div>
  );
}

function Contact() {
  const [form, setForm] = useState({ name: "", email: "", message: "" });
  function submit(e) {
    e.preventDefault();
    alert('Thanks for contacting us! (This is a demo.)');
    setForm({ name: "", email: "", message: "" });
  }

  return (
    <div className="max-w-3xl mx-auto py-8 px-4 sm:px-6 lg:px-8">
      <h1 className="text-2xl font-semibold mb-4">Contact</h1>
      <form onSubmit={submit} className="bg-white p-4 rounded shadow">
        <label className="block">Name<input value={form.name} onChange={(e) => setForm({...form, name: e.target.value})} className="w-full mt-1 px-3 py-2 border rounded" /></label>
        <label className="block mt-3">Email<input value={form.email} onChange={(e) => setForm({...form, email: e.target.value})} className="w-full mt-1 px-3 py-2 border rounded" /></label>
        <label className="block mt-3">Message<textarea value={form.message} onChange={(e) => setForm({...form, message: e.target.value})} className="w-full mt-1 px-3 py-2 border rounded" /></label>
        <div className="mt-3">
          <button type="submit" className="px-4 py-2 bg-blue-600 text-white rounded">Send</button>
        </div>
      </form>

      <div className="mt-6 text-gray-600">
        <p>Helpline numbers: Ambulance 102 | Health Helpline 104</p>
      </div>
    </div>
  );
}

export default function App() {
  return (
    <Router>
      <div className="min-h-screen bg-gray-50">
        <TopNav />

        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/chat" element={<ChatbotPage />} />
          <Route path="/library" element={<Library />} />
          <Route path="/library/:id" element={<DiseaseDetail />} />
          <Route path="/quizzes" element={<Quizzes />} />
          <Route path="/about" element={<About />} />
          <Route path="/contact" element={<Contact />} />
          <Route path="/emergency" element={<Emergency />} />
          <Route path="*" element={<div className="p-8">Page not found. <Link to="/">Go Home</Link></div>} />
        </Routes>

        <footer className="bg-white border-t mt-12">
          <div className="max-w-7xl mx-auto py-6 px-4 sm:px-6 lg:px-8 text-sm text-gray-600">© 2025 HealthAware AI · Trusted public health information for awareness and prevention.</div>
        </footer>
      </div>
    </Router>
  );
}
