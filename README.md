import React, { useEffect, useState } from "react";
import { LineChart, Line, XAxis, YAxis, Tooltip, ResponsiveContainer, BarChart, Bar, CartesianGrid, Legend } from "recharts";

// FitnessTrackerApp.jsx
// Single-file React component (default export) built with Tailwind classes.
// Features:
// - Log activities manually (type, duration, calories, steps, date)
// - Dashboard with daily & weekly summaries, graphs, progress bars
// - Local persistence using localStorage (key: fitnessData_v1)
// - Optional Firebase integration (commented section)

// To use:
// 1) Create a React app (Vite or CRA). Install dependencies: recharts.
//    Example (Vite + npm):
//      npm create vite@latest my-app -- --template react
//      cd my-app
//      npm install
//      npm install recharts
//      (optional) set up Tailwind for nicer visuals, or include your own CSS
// 2) Drop this file into src/, import and render <FitnessTrackerApp /> in App.jsx.

const STORAGE_KEY = "fitnessData_v1";

const defaultActivities = [
  // sample seed data for first load (can be removed)
  { id: 1, date: todayStr(-1), type: "Walking", duration: 30, calories: 120, steps: 3500, notes: "Evening walk" },
  { id: 2, date: todayStr(0), type: "Running", duration: 20, calories: 220, steps: 3200, notes: "Park" },
];

function todayStr(offsetDays = 0) {
  const d = new Date();
  d.setDate(d.getDate() + offsetDays);
  return d.toISOString().slice(0, 10);
}

function uid() {
  return Math.floor(Math.random() * 1e9);
}

export default function FitnessTrackerApp() {
  const [activities, setActivities] = useState(loadFromStorage());
  const [form, setForm] = useState({ date: todayStr(0), type: "Walking", duration: "30", calories: "100", steps: "0", notes: "" });
  const [editingId, setEditingId] = useState(null);
  const [filterDate, setFilterDate] = useState(todayStr(0));

  useEffect(() => {
    saveToStorage(activities);
  }, [activities]);

  function addOrUpdateActivity(e) {
    e.preventDefault();
    const payload = {
      id: editingId || uid(),
      date: form.date,
      type: form.type,
      duration: Number(form.duration) || 0,
      calories: Number(form.calories) || 0,
      steps: Number(form.steps) || 0,
      notes: form.notes,
    };

    if (editingId) {
      setActivities((s) => s.map((it) => (it.id === editingId ? payload : it)));
      setEditingId(null);
    } else {
      setActivities((s) => [payload, ...s]);
    }

    setForm({ date: todayStr(0), type: "Walking", duration: "30", calories: "100", steps: "0", notes: "" });
  }

  function editActivity(act) {
    setEditingId(act.id);
    setForm({ date: act.date, type: act.type, duration: String(act.duration), calories: String(act.calories), steps: String(act.steps), notes: act.notes || "" });
  }

  function removeActivity(id) {
    if (!confirm("Delete this record?")) return;
    setActivities((s) => s.filter((a) => a.id !== id));
  }

  function resetData() {
    if (!confirm("Reset all data to empty?")) return;
    setActivities([]);
  }

  // Derived summaries
  const todaysActivities = activities.filter((a) => a.date === filterDate);
  const dailySummary = summarizeList(todaysActivities);
  const weeklyData = getLast7DaysTotals(activities);

  return (
    <div className="min-h-screen bg-slate-50 p-4 md:p-8">
      <div className="max-w-5xl mx-auto">
        <header className="flex items-center justify-between mb-6">
          <h1 className="text-2xl md:text-3xl font-semibold">Fitness Tracker</h1>
          <div className="text-sm text-slate-600">Simple — log workouts, steps & calories</div>
        </header>

        <main className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {/* Left: Entry form and list */}
          <section className="md:col-span-1 bg-white rounded-2xl p-4 shadow-sm">
            <h2 className="font-medium mb-2">Log activity</h2>
            <form onSubmit={addOrUpdateActivity} className="space-y-3">
              <div>
                <label className="block text-xs text-slate-600">Date</label>
                <input type="date" value={form.date} onChange={(e) => setForm({ ...form, date: e.target.value })} className="w-full mt-1 p-2 rounded-md border" />
              </div>

              <div>
                <label className="block text-xs text-slate-600">Type</label>
                <select value={form.type} onChange={(e) => setForm({ ...form, type: e.target.value })} className="w-full mt-1 p-2 rounded-md border">
                  <option>Walking</option>
                  <option>Running</option>
                  <option>Cycling</option>
                  <option>Strength</option>
                  <option>Yoga</option>
                  <option>Other</option>
                </select>
              </div>

              <div className="grid grid-cols-3 gap-2">
                <div>
                  <label className="block text-xs text-slate-600">Duration (min)</label>
                  <input type="number" min="0" value={form.duration} onChange={(e) => setForm({ ...form, duration: e.target.value })} className="w-full mt-1 p-2 rounded-md border" />
                </div>
                <div>
                  <label className="block text-xs text-slate-600">Calories</label>
                  <input type="number" min="0" value={form.calories} onChange={(e) => setForm({ ...form, calories: e.target.value })} className="w-full mt-1 p-2 rounded-md border" />
                </div>
                <div>
                  <label className="block text-xs text-slate-600">Steps</label>
                  <input type="number" min="0" value={form.steps} onChange={(e) => setForm({ ...form, steps: e.target.value })} className="w-full mt-1 p-2 rounded-md border" />
                </div>
              </div>

              <div>
                <label className="block text-xs text-slate-600">Notes</label>
                <input type="text" value={form.notes} onChange={(e) => setForm({ ...form, notes: e.target.value })} className="w-full mt-1 p-2 rounded-md border" />
              </div>

              <div className="flex gap-2">
                <button type="submit" className="px-3 py-2 rounded-lg bg-sky-600 text-white font-medium">{editingId ? "Save" : "Add"}</button>
                {editingId && (
                  <button type="button" onClick={() => { setEditingId(null); setForm({ date: todayStr(0), type: "Walking", duration: "30", calories: "100", steps: "0", notes: "" }); }} className="px-3 py-2 rounded-lg border">Cancel</button>
                )}
                <button type="button" onClick={() => { setForm({ date: todayStr(0), type: "Walking", duration: "30", calories: "100", steps: "0", notes: "" }); setEditingId(null); }} className="px-3 py-2 rounded-lg border">Clear</button>
              </div>
            </form>

            <hr className="my-4" />

            <div className="flex items-center justify-between mb-2">
              <h3 className="text-sm font-medium">Today's records</h3>
              <div className="text-xs text-slate-500">Filter date</div>
            </div>
            <div className="flex gap-2 items-center mb-3">
              <input type="date" value={filterDate} onChange={(e) => setFilterDate(e.target.value)} className="p-2 rounded-md border" />
              <button onClick={() => setFilterDate(todayStr(0))} className="text-sm text-slate-600">Today</button>
            </div>

            <div className="space-y-2 max-h-72 overflow-auto">
              {todaysActivities.length === 0 && <div className="text-xs text-slate-500">No records for selected date.</div>}
              {todaysActivities.map((a) => (
                <div key={a.id} className="border rounded-lg p-2 flex justify-between items-start">
                  <div>
                    <div className="font-medium">{a.type} · {a.duration} min</div>
                    <div className="text-xs text-slate-500">{a.calories} kcal · {a.steps} steps</div>
                    {a.notes && <div className="text-xs mt-1">{a.notes}</div>}
                  </div>
                  <div className="flex flex-col gap-2 items-end">
                    <div className="flex gap-1">
                      <button onClick={() => editActivity(a)} className="text-xs px-2 py-1 rounded-md border">Edit</button>
                      <button onClick={() => removeActivity(a.id)} className="text-xs px-2 py-1 rounded-md border text-red-600">Delete</button>
                    </div>
                    <div className="text-xs text-slate-400">#{a.id}</div>
                  </div>
                </div>
              ))}
            </div>

            <div className="mt-4 flex gap-2">
              <button onClick={() => downloadJSON(activities)} className="px-3 py-2 rounded-lg border text-sm">Export</button>
              <button onClick={() => { const imported = prompt("Paste JSON exported data:"); try { const data = JSON.parse(imported); setActivities(Array.isArray(data) ? data : []); alert('Imported'); } catch (err) { alert('Invalid JSON'); } }} className="px-3 py-2 rounded-lg border text-sm">Import</button>
              <button onClick={resetData} className="px-3 py-2 rounded-lg border text-sm text-red-600">Reset</button>
            </div>
          </section>

          {/* Middle + Right: Dashboard */}
          <section className="md:col-span-2 space-y-4">
            <div className="bg-white rounded-2xl p-4 shadow-sm">
              <h2 className="font-medium mb-2">Summary — {filterDate}</h2>

              <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                <SummaryCard title="Calories" value={dailySummary.calories} unit="kcal" target={500} />
                <SummaryCard title="Duration" value={dailySummary.duration} unit="min" target={60} />
                <SummaryCard title="Steps" value={dailySummary.steps} unit="steps" target={8000} />
              </div>

              <div className="mt-4">
                <h3 className="text-sm font-medium mb-2">Weekly activity</h3>
                <div style={{ height: 180 }}>
                  <ResponsiveContainer width="100%" height="100%">
                    <BarChart data={weeklyData} margin={{ top: 10, right: 20, left: 0, bottom: 0 }}>
                      <CartesianGrid strokeDasharray="3 3" />
                      <XAxis dataKey="day" />
                      <YAxis />
                      <Tooltip />
                      <Legend verticalAlign="top" height={24} />
                      <Bar dataKey="calories" />
                      <Bar dataKey="steps" />
                    </BarChart>
                  </ResponsiveContainer>
                </div>
              </div>
            </div>

            <div className="bg-white rounded-2xl p-4 shadow-sm">
              <h3 className="font-medium mb-2">Trends</h3>
              <div style={{ height: 220 }}>
                <ResponsiveContainer width="100%" height="100%">
                  <LineChart data={weeklyData} margin={{ top: 10, right: 20, left: 0, bottom: 0 }}>
                    <XAxis dataKey="day" />
                    <YAxis />
                    <Tooltip />
                    <Line type="monotone" dataKey="calories" strokeWidth={2} />
                    <Line type="monotone" dataKey="steps" strokeWidth={2} />
                  </LineChart>
                </ResponsiveContainer>
              </div>
            </div>

            <div className="bg-white rounded-2xl p-4 shadow-sm">
              <h3 className="font-medium mb-2">All records (recent first)</h3>
              <div className="max-h-64 overflow-auto">
                <table className="w-full text-sm">
                  <thead className="text-slate-500 text-xs border-b">
                    <tr>
                      <th className="py-2 text-left">Date</th>
                      <th className="py-2 text-left">Type</th>
                      <th className="py-2 text-right">Duration</th>
                      <th className="py-2 text-right">Calories</th>
                      <th className="py-2 text-right">Steps</th>
                      <th className="py-2">Action</th>
                    </tr>
                  </thead>
                  <tbody>
                    {activities.length === 0 && (
                      <tr>
                        <td colSpan={6} className="py-4 text-center text-xs text-slate-500">No records yet — add your first activity.</td>
                      </tr>
                    )}
                    {activities.map((a) => (
                      <tr key={a.id} className="border-b">
                        <td className="py-2">{a.date}</td>
                        <td className="py-2">{a.type}</td>
                        <td className="py-2 text-right">{a.duration}</td>
                        <td className="py-2 text-right">{a.calories}</td>
                        <td className="py-2 text-right">{a.steps}</td>
                        <td className="py-2 text-center"><button onClick={() => editActivity(a)} className="text-xs px-2 py-1 rounded-md border">Edit</button></td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>
          </section>
        </main>

        <footer className="mt-6 text-center text-slate-500 text-xs">Data saved locally on this device. You can export/import JSON or connect Firebase (see code comments).</footer>
      </div>
    </div>
  );
}

function SummaryCard({ title, value, unit, target }) {
  const pct = Math.min(100, Math.round((value / (target || 1)) * 100));
  return (
    <div className="bg-slate-50 rounded-lg p-3">
      <div className="text-xs text-slate-500">{title}</div>
      <div className="flex items-baseline gap-2">
        <div className="text-2xl font-semibold">{value}</div>
        <div className="text-sm text-slate-500">{unit}</div>
      </div>
      <div className="mt-2 w-full bg-white rounded-full h-2 border overflow-hidden">
        <div style={{ width: `${pct}%` }} className="h-full rounded-full bg-sky-600" />
      </div>
      <div className="text-xs text-slate-400 mt-1">{pct}% of {target} {unit}</div>
    </div>
  );
}

function loadFromStorage() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return defaultActivities;
    const parsed = JSON.parse(raw);
    if (!Array.isArray(parsed)) return defaultActivities;
    return parsed;
  } catch (err) {
    console.warn("Failed to load storage:", err);
    return defaultActivities;
  }
}

function saveToStorage(data) {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
  } catch (err) {
    console.warn("Failed to save:", err);
  }
}

function summarizeList(list) {
  return list.reduce(
    (acc, cur) => {
      acc.calories += Number(cur.calories) || 0;
      acc.duration += Number(cur.duration) || 0;
      acc.steps += Number(cur.steps) || 0;
      return acc;
    },
    { calories: 0, duration: 0, steps: 0 }
  );
}

function getLast7DaysTotals(all) {
  const out = [];
  for (let i = 6; i >= 0; i--) {
    const d = new Date();
    d.setDate(d.getDate() - i);
    const key = d.toISOString().slice(0, 10);
    const list = all.filter((it) => it.date === key);
    const sum = summarizeList(list);
    out.push({ day: d.toLocaleDateString(undefined, { weekday: "short" }), calories: sum.calories, steps: sum.steps });
  }
  return out;
}

function downloadJSON(data) {
  const blob = new Blob([JSON.stringify(data, null, 2)], { type: "application/json" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "fitness-export.json";
  a.click();
  URL.revokeObjectURL(url);
}

/*
Optional: Firebase integration (Realtime DB or Firestore)
1) npm install firebase
2) create a Firebase project, enable Firestore or Realtime DB
3) add your config here and uncomment the code below to sync (be mindful of security rules)

// import { initializeApp } from 'firebase/app';
// import { getFirestore, collection, addDoc, getDocs } from 'firebase/firestore';
// const firebaseConfig = { apiKey: '...', authDomain: '...', projectId: '...' };
// const app = initializeApp(firebaseConfig);
// const db = getFirestore(app);
// async function uploadAllToFirestore(data) {
//   const col = collection(db, 'users/guest/activities');
//   for (const item of data) {
//     await addDoc(col, item);
//   }
// }

*/
