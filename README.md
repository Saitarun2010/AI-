import React, { useMemo, useState } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Button } from "@/components/ui/button";
import { Badge } from "@/components/ui/badge";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Checkbox } from "@/components/ui/checkbox";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Textarea } from "@/components/ui/textarea";
import { AlertCircle, CheckCircle2, Clock, Mail, Search, ShieldAlert, User, XCircle } from "lucide-react";
import { motion } from "framer-motion";
import { PieChart, Pie, Cell, Tooltip, ResponsiveContainer, BarChart, Bar, XAxis, YAxis, CartesianGrid, Legend } from "recharts";

/**
 * AI-Powered Support Email Assistant — Single-file React demo
 *
 * What this does (offline, no external APIs):
 * 1) Loads provided CSV sample emails
 * 2) Filters by support-like subjects
 * 3) Extracts key info (issue type, sentiment, priority, entities)
 * 4) Builds a priority queue (urgent first)
 * 5) Generates draft responses (empathetic, context-aware, RAG-lite using a tiny KB)
 * 6) Shows dashboard analytics + editable replies
 *
 * Tech notes:
 * - Uses Tailwind + shadcn/ui + lucide-react + recharts
 * - All logic is local and deterministic for a hackathon-ready prototype
 */

// ---- 1) Sample CSV provided by user ----
const RAW_CSV = `sender,subject,body,sent_date
eve@startup.io,Help required with account verification,"Do you support integration with third-party APIs? Specifically, I’m looking for CRM integration options.",2025-08-19 00:58:09
 diana@client.co,General query about subscription,"Hi team, I am unable to log into my account since yesterday. Could you please help me resolve this issue?",2025-08-25 00:58:09
 eve@startup.io,Immediate support needed for billing error,"Hello, I wanted to understand the pricing tiers better. Could you share a detailed breakdown?",2025-08-20 12:58:09
 alice@example.com,Urgent request: system access blocked,"Hi team, I am unable to log into my account since yesterday. Could you please help me resolve this issue?",2025-08-21 21:58:09
 eve@startup.io,Question: integration with API,"Despite multiple attempts, I cannot reset my password. The reset link doesn’t seem to work.",2025-08-20 04:58:09
 alice@example.com,Critical help needed for downtime,"Hi team, I am unable to log into my account since yesterday. Could you please help me resolve this issue?",2025-08-18 08:58:09
 diana@client.co,Help required with account verification,There is a billing error where I was charged twice. This needs immediate correction.,2025-08-20 19:58:09
 diana@client.co,Support needed for login issue,I am facing issues with verifying my account. The verification email never arrived. Can you assist?,2025-08-23 06:58:09
 alice@example.com,General query about subscription,"Our servers are down, and we need immediate support. This is highly critical.",2025-08-26 02:58:09
 alice@example.com,Help required with account verification,"Do you support integration with third-party APIs? Specifically, I’m looking for CRM integration options.",2025-08-21 13:58:09
 diana@client.co,Support needed for login issue,"Hi team, I am unable to log into my account since yesterday. Could you please help me resolve this issue?",2025-08-26 15:58:09
 alice@example.com,Help required with account verification,"Do you support integration with third-party APIs? Specifically, I’m looking for CRM integration options.",2025-08-24 05:58:09
 eve@startup.io,Critical help needed for downtime,"Our servers are down, and we need immediate support. This is highly critical.",2025-08-21 19:58:09
 alice@example.com,Query about product pricing,There is a billing error where I was charged twice. This needs immediate correction.,2025-08-24 13:58:09
 alice@example.com,General query about subscription,I am facing issues with verifying my account. The verification email never arrived. Can you assist?,2025-08-26 01:58:09
 alice@example.com,Immediate support needed for billing error,"Despite multiple attempts, I cannot reset my password. The reset link doesn’t seem to work.",2025-08-19 07:58:09
 charlie@partner.org,Help required with account verification,"This is urgent – our system is completely inaccessible, and this is affecting our operations.",2025-08-18 00:58:09
 diana@client.co,Request for refund process clarification,Could you clarify the steps involved in requesting a refund? I submitted one last week but have no update.,2025-08-22 17:58:09
 eve@startup.io,Query about product pricing,"Our servers are down, and we need immediate support. This is highly critical.",2025-08-22 09:58:09
 bob@customer.com,Urgent request: system access blocked,"Despite multiple attempts, I cannot reset my password. The reset link doesn’t seem to work.",2025-08-19 13:58:09`;

// ---- 2) Helpers: CSV parsing, date utils ----
function parseCSV(csv) {
  const lines = csv.split(/\r?\n/).filter(Boolean);
  const headers = lines.shift().split(",").map((h) => h.trim());
  return lines.map((line) => {
    // Handle quoted bodies containing commas
    // Split by commas not inside quotes
    const parts = [];
    let current = "";
    let inQuotes = false;
    for (let i = 0; i < line.length; i++) {
      const ch = line[i];
      if (ch === '"') {
        inQuotes = !inQuotes;
      } else if (ch === "," && !inQuotes) {
        parts.push(current);
        current = "";
      } else {
        current += ch;
      }
    }
    parts.push(current);
    const obj = {};
    headers.forEach((h, idx) => (obj[h] = (parts[idx] || "").trim().replace(/^"|"$/g, "")));
    return obj;
  });
}

function toDate(s) {
  // Treat input as local time string
  return new Date(s.replace(" ", "T"));
}

// ---- 3) NLP-lite: keyword rules for sentiment & priority ----
const NEGATIVE_TERMS = [
  "urgent", "immediate", "immediately", "critical", "down", "blocked", "inaccessible", "cannot", "can’t", "can't",
  "unable", "doesn’t work", "doesn't work", "error", "charged twice", "affecting our operations"
];
const POSITIVE_TERMS = ["thanks", "thank you", "appreciate", "great", "love"];
const URGENCY_TERMS = [
  "urgent", "immediate", "immediately", "critical", "down", "blocked", "cannot access", "inaccessible", "system access blocked",
  "charged twice", "highly critical"
];

const ISSUE_PATTERNS = [
  { key: "login", patterns: ["log in", "login", "sign in", "cannot log", "unable to log"], kb: "Login issues can be caused by incorrect credentials, SSO mismatches, or rate-limits. Verify account status and reset flows." },
  { key: "password_reset", patterns: ["reset my password", "password", "reset link"], kb: "Password resets: links expire in 15 minutes. Ensure emails aren’t in spam and that the user’s email is verified." },
  { key: "verification", patterns: ["verify", "verification email", "account verification"], kb: "Verification emails: check spam, allow our domain, and request a new link from Settings > Security." },
  { key: "billing", patterns: ["billing", "charged twice", "invoice", "refund"], kb: "Billing: double charges can occur on card reattempts. We refund duplicates within 3–5 business days." },
  { key: "pricing", patterns: ["pricing", "price tiers", "subscription"], kb: "Pricing tiers: Starter, Growth, Enterprise. Features scale by seats, API limits, and support SLAs." },
  { key: "integration", patterns: ["integration", "api", "crm"], kb: "Integrations: REST & Webhooks. CRM connectors for HubSpot, Salesforce, and Zoho via OAuth 2.0." },
  { key: "downtime", patterns: ["down", "downtime", "inaccessible", "system is completely inaccessible", "servers are down"], kb: "Incident response: check Status Page, open a P1 ticket, and share incident ID with affected customers." }
];

const SUPPORT_TERMS = ["support", "query", "request", "help"]; // subject filter

function includesAny(text, terms) {
  const t = text.toLowerCase();
  return terms.some((k) => t.includes(k));
}

function detectSentiment(text) {
  const low = text.toLowerCase();
  const neg = NEGATIVE_TERMS.some((t) => low.includes(t));
  const pos = POSITIVE_TERMS.some((t) => low.includes(t));
  if (neg && !pos) return "Negative";
  if (pos && !neg) return "Positive";
  return "Neutral";
}

function detectUrgency(subject, body) {
  return includesAny(subject + " " + body, URGENCY_TERMS) ? "Urgent" : "Not urgent";
}

function extractIssueKeys(text) {
  const low = text.toLowerCase();
  const keys = ISSUE_PATTERNS.filter((p) => p.patterns.some((x) => low.includes(x))).map((p) => p.key);
  return Array.from(new Set(keys));
}

function extractEntities({ sender, subject, body }) {
  // Very simple extractors
  const phones = Array.from((subject + "\n" + body).matchAll(/\+?\d[\d\s\-]{7,}\d/g)).map((m) => m[0]);
  const emails = Array.from((subject + "\n" + body).matchAll(/[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}/gi)).map((m) => m[0]);
  const issues = extractIssueKeys(subject + "\n" + body);
  return {
    sender,
    phones: Array.from(new Set(phones)),
    emails: Array.from(new Set(emails.filter((e) => e.toLowerCase() !== sender.toLowerCase()))),
    issues,
  };
}

// ---- 4) RAG-lite: tiny KB lookup for response composition ----
const KB = ISSUE_PATTERNS.reduce((acc, p) => {
  acc[p.key] = p.kb;
  return acc;
}, /** @type {Record<string,string>} */({}));

function composeDraftReply(rec) {
  const { sender, subject, body, entities, sentiment, priority } = rec;
  const name = sender.split("@")[0].split(".")[0];
  const topic = entities.issues[0] || "general";

  const empathy = sentiment === "Negative"
    ? "I’m sorry for the trouble you’re facing. We understand how disruptive this can be and we’re on it right away."
    : "Happy to help with this!";

  const kbNote = entities.issues.map((k) => `• ${KB[k]}`).join("\n") || "• We’ll review your account details and follow up with next steps.";

  // A touch of context-awareness
  let subjectHint = "your request";
  if (topic === "billing") subjectHint = "the billing discrepancy";
  else if (topic === "downtime") subjectHint = "the service disruption";
  else if (topic === "password_reset") subjectHint = "the password reset issue";
  else if (topic === "login") subjectHint = "the login issue";
  else if (topic === "verification") subjectHint = "the account verification";
  else if (topic === "integration") subjectHint = "the integration questions";
  else if (topic === "pricing") subjectHint = "the pricing details";

  const sla = priority === "Urgent" ? "within 1 hour" : "within 1 business day";

  return (
`Subject: Re: ${subject}

Hi ${capitalize(name)},

${empathy}

Here’s what we’ll do regarding ${subjectHint}:
${kbNote}

Next steps:
1) I’ve created a support ticket and escalated it to the right team (${priority.toLowerCase()} queue).
2) We’ll update you ${sla}. If anything changes, we’ll reach out sooner.

If you can share any additional details (screenshots, timestamps, account ID), that will help us resolve this faster.

Best regards,
Support Team\n`
  );
}

function capitalize(s) {
  try {
    return s ? s.charAt(0).toUpperCase() + s.slice(1) : s;
  } catch {
    return s;
  }
}

// ---- 5) Main data preparation ----
function prepareRecords(csvRows) {
  const now = new Date();
  const filtered = csvRows
    .map((r, idx) => ({ id: idx + 1, sender: r.sender.trim(), subject: r.subject.trim(), body: r.body.trim(), sentAt: toDate(r.sent_date) }))
    .filter((r) => includesAny(r.subject, SUPPORT_TERMS))
    .map((r) => {
      const sentiment = detectSentiment(r.subject + "\n" + r.body);
      const priority = detectUrgency(r.subject, r.body);
      const entities = extractEntities({ sender: r.sender, subject: r.subject, body: r.body });
      return {
        ...r,
        sentiment,
        priority,
        entities,
      };
    });

  // priority queue: urgent first, then most recent
  filtered.sort((a, b) => {
    if (a.priority !== b.priority) return a.priority === "Urgent" ? -1 : 1;
    return b.sentAt.getTime() - a.sentAt.getTime();
  });

  return filtered;
}

// ---- 6) Analytics helpers ----
function computeStats(records) {
  const total = records.length;
  const last24Cutoff = new Date(Date.now() - 24 * 60 * 60 * 1000);
  const last24 = records.filter((r) => r.sentAt >= last24Cutoff).length;
  const urgent = records.filter((r) => r.priority === "Urgent").length;
  const bySentiment = Object.fromEntries([
    ["Positive", records.filter((r) => r.sentiment === "Positive").length],
    ["Neutral", records.filter((r) => r.sentiment === "Neutral").length],
    ["Negative", records.filter((r) => r.sentiment === "Negative").length],
  ]);

  // pretend some are resolved for demo (newest 30% pending)
  const resolvedCount = Math.floor(total * 0.7);
  const pendingCount = total - resolvedCount;

  return { total, last24, urgent, bySentiment, resolvedCount, pendingCount };
}

// ---- 7) UI Component ----
export default function AIPoweredEmailAssistant() {
  const rows = useMemo(() => parseCSV(RAW_CSV), []);
  const records = useMemo(() => prepareRecords(rows), [rows]);
  const stats = useMemo(() => computeStats(records), [records]);

  const [search, setSearch] = useState("");
  const [sentimentFilter, setSentimentFilter] = useState("All");
  const [priorityOnlyUrgent, setPriorityOnlyUrgent] = useState(false);
  const [selectedId, setSelectedId] = useState(records[0]?.id);
  const selected = records.find((r) => r.id === selectedId);

  const visible = records.filter((r) => {
    const s = (r.sender + " " + r.subject + " " + r.body).toLowerCase();
    const matchesSearch = s.includes(search.toLowerCase());
    const matchesSentiment = sentimentFilter === "All" || r.sentiment === sentimentFilter;
    const matchesUrgency = !priorityOnlyUrgent || r.priority === "Urgent";
    return matchesSearch && matchesSentiment && matchesUrgency;
  });

  const sentimentData = [
    { name: "Positive", value: stats.bySentiment.Positive },
    { name: "Neutral", value: stats.bySentiment.Neutral },
    { name: "Negative", value: stats.bySentiment.Negative },
  ];

  const categoryBuckets = useMemo(() => {
    const counts = {};
    records.forEach((r) => {
      const k = r.entities.issues[0] || "general";
      counts[k] = (counts[k] || 0) + 1;
    });
    return Object.entries(counts).map(([k, v]) => ({ category: k, count: v }));
  }, [records]);

  return (
    <div className="min-h-screen w-full bg-gradient-to-b from-slate-50 to-white p-6">
      <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.4 }} className="mx-auto max-w-7xl space-y-6">
        <header className="flex flex-col gap-3 sm:flex-row sm:items-end sm:justify-between">
          <div>
            <h1 className="text-3xl font-bold">AI-Powered Communication Assistant</h1>
            <p className="text-slate-500">Filter, prioritize, and auto-draft responses to support emails.</p>
          </div>
          <div className="flex items-center gap-2">
            <Input placeholder="Search emails…" className="w-64" value={search} onChange={(e) => setSearch(e.target.value)} />
            <Button variant="secondary"><Search className="h-4 w-4" /></Button>
          </div>
        </header>

        {/* KPIs */}
        <div className="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
          <KPI icon={<Mail className="h-5 w-5" />} label="Filtered Support Emails" value={records.length} />
          <KPI icon={<ShieldAlert className="h-5 w-5" />} label="Urgent" value={stats.urgent} />
          <KPI icon={<Clock className="h-5 w-5" />} label="Last 24h" value={stats.last24} />
          <KPI icon={<CheckCircle2 className="h-5 w-5" />} label="Resolved" value={stats.resolvedCount} subText={`${stats.pendingCount} pending`} />
        </div>

        {/* Analytics */}
        <div className="grid gap-4 lg:grid-cols-3">
          <Card className="lg:col-span-1">
            <CardHeader>
              <CardTitle>Sentiment Distribution</CardTitle>
            </CardHeader>
            <CardContent className="h-64">
              <ResponsiveContainer width="100%" height="100%">
                <PieChart>
                  <Pie data={sentimentData} dataKey="value" nameKey="name" outerRadius={85} label />
                  <Tooltip />
                </PieChart>
              </ResponsiveContainer>
            </CardContent>
          </Card>
          <Card className="lg:col-span-2">
            <CardHeader>
              <CardTitle>Issues by Category</CardTitle>
            </CardHeader>
            <CardContent className="h-64">
              <ResponsiveContainer width="100%" height="100%">
                <BarChart data={categoryBuckets}>
                  <CartesianGrid strokeDasharray="3 3" />
                  <XAxis dataKey="category" />
                  <YAxis allowDecimals={false} />
                  <Tooltip />
                  <Legend />
                  <Bar dataKey="count" name="Emails" />
                </BarChart>
              </ResponsiveContainer>
            </CardContent>
          </Card>
        </div>

        {/* Filters + List */}
        <div className="grid gap-4 lg:grid-cols-3">
          <Card className="lg:col-span-1">
            <CardHeader>
              <CardTitle>Filters</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              <div className="space-y-2">
                <label className="text-sm font-medium">Sentiment</label>
                <Select value={sentimentFilter} onValueChange={setSentimentFilter}>
                  <SelectTrigger>
                    <SelectValue placeholder="All" />
                  </SelectTrigger>
                  <SelectContent>
                    <SelectItem value="All">All</SelectItem>
                    <SelectItem value="Positive">Positive</SelectItem>
                    <SelectItem value="Neutral">Neutral</SelectItem>
                    <SelectItem value="Negative">Negative</SelectItem>
                  </SelectContent>
                </Select>
              </div>
              <div className="flex items-center gap-2">
                <Checkbox id="urgentOnly" checked={priorityOnlyUrgent} onCheckedChange={(v) => setPriorityOnlyUrgent(Boolean(v))} />
                <label htmlFor="urgentOnly" className="text-sm">Urgent only</label>
              </div>
              <div className="text-xs text-slate-500">Subjects must include one of: <b>Support</b>, <b>Query</b>, <b>Request</b>, <b>Help</b>.</div>
            </CardContent>
          </Card>

          <Card className="lg:col-span-2">
            <CardHeader>
              <CardTitle>Priority Queue</CardTitle>
            </CardHeader>
            <CardContent className="space-y-3">
              <div className="max-h-[420px] overflow-auto rounded-2xl border">
                <table className="w-full text-sm">
                  <thead className="sticky top-0 bg-slate-50">
                    <tr className="text-left">
                      <th className="px-3 py-2">Priority</th>
                      <th className="px-3 py-2">Sender</th>
                      <th className="px-3 py-2">Subject</th>
                      <th className="px-3 py-2">Sent</th>
                      <th className="px-3 py-2">Sentiment</th>
                    </tr>
                  </thead>
                  <tbody>
                    {visible.map((r) => (
                      <tr key={r.id} className={`cursor-pointer border-t hover:bg-slate-50 ${selectedId === r.id ? "bg-slate-50" : ""}`} onClick={() => setSelectedId(r.id)}>
                        <td className="px-3 py-2">
                          {r.priority === "Urgent" ? (
                            <Badge variant="destructive">Urgent</Badge>
                          ) : (
                            <Badge variant="outline">Not urgent</Badge>
                          )}
                        </td>
                        <td className="px-3 py-2 flex items-center gap-2"><User className="h-4 w-4" />{r.sender}</td>
                        <td className="px-3 py-2">{r.subject}</td>
                        <td className="px-3 py-2">{r.sentAt.toLocaleString()}</td>
                        <td className="px-3 py-2">
                          <SentimentPill s={r.sentiment} />
                        </td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </CardContent>
          </Card>
        </div>

        {/* Detail + Draft Reply */}
        {selected && (
          <div className="grid gap-4 lg:grid-cols-2">
            <Card>
              <CardHeader>
                <CardTitle>Email Details</CardTitle>
              </CardHeader>
              <CardContent className="space-y-3">
                <div className="flex flex-wrap items-center gap-2 text-sm">
                  {selected.priority === "Urgent" ? (
                    <Badge className="bg-red-600">Urgent</Badge>
                  ) : (
                    <Badge variant="secondary">Not urgent</Badge>
                  )}
                  <SentimentPill s={selected.sentiment} />
                </div>
                <div className="space-y-1">
                  <div className="text-xs text-slate-500">From</div>
                  <div className="font-medium">{selected.sender}</div>
                </div>
                <div className="space-y-1">
                  <div className="text-xs text-slate-500">Subject</div>
                  <div className="font-medium">{selected.subject}</div>
                </div>
                <div className="space-y-1">
                  <div className="text-xs text-slate-500">Received</div>
                  <div className="font-medium">{selected.sentAt.toLocaleString()}</div>
                </div>
                <div className="space-y-1">
                  <div className="text-xs text-slate-500">Body</div>
                  <div className="rounded-2xl border bg-white p-3 text-sm whitespace-pre-wrap">{selected.body}</div>
                </div>
                <div className="space-y-2">
                  <div className="text-xs text-slate-500">Extracted Information</div>
                  <div className="flex flex-wrap gap-2">
                    {selected.entities.issues.length > 0 ? selected.entities.issues.map((i) => (
                      <Badge key={i} variant="outline">{i}</Badge>
                    )) : <Badge variant="outline">general</Badge>}
                  </div>
                  <div className="text-xs text-slate-600">Phones: {selected.entities.phones.length ? selected.entities.phones.join(', ') : '—'}</div>
                  <div className="text-xs text-slate-600">Other Emails: {selected.entities.emails.length ? selected.entities.emails.join(', ') : '—'}</div>
                </div>
              </CardContent>
            </Card>

            <DraftReplyCard record={selected} />
          </div>
        )}

        {/* Docs / Setup */}
        <Card>
          <CardHeader>
            <CardTitle>Architecture & Setup (Prototype)</CardTitle>
          </CardHeader>
          <CardContent className="space-y-3 text-sm text-slate-700">
            <ul className="list-disc pl-5 space-y-1">
              <li><b>Retrieval</b>: Replace the CSV loader with Gmail/IMAP/Outlook Graph API; store messages in a DB (SQLite/Postgres). Cron a poller every 1–5 min.</li>
              <li><b>Filtering</b>: Subjects containing Support/Query/Request/Help (case-insensitive). Add additional allowlists/regex as needed.</li>
              <li><b>Categorization</b>: Current rules are keyword-based (login, password_reset, verification, billing, pricing, integration, downtime). Swap with transformer classifiers for production.</li>
              <li><b>Sentiment & Priority</b>: Rule-based here. In production, use a sentiment model and an urgency classifier trained on your data.</li>
              <li><b>RAG</b>: This demo uses an inline KB. In production, embed internal docs/FAQs with vector search (e.g., pgvector) and ground GPT responses with citations.</li>
              <li><b>Responses</b>: Drafts are generated with empathy + KB snippets. Route <i>Urgent</i> to the head of a processing queue. Add approval + one-click send via SMTP/Graph API.</li>
              <li><b>Analytics</b>: The dashboard shows KPIs, sentiments, and category volumes. Extend with SLA breach alerts and agent performance.</li>
              <li><b>Security</b>: Use service accounts, encrypted secrets (Vault), and least-privilege scopes for mail APIs.</li>
            </ul>
          </CardContent>
        </Card>
      </motion.div>
    </div>
  );
}

function KPI({ icon, label, value, subText }) {
  return (
    <Card className="rounded-2xl">
      <CardContent className="flex items-center gap-3 p-5">
        <div className="rounded-2xl bg-slate-100 p-3">{icon}</div>
        <div>
          <div className="text-2xl font-bold leading-6">{value}</div>
          <div className="text-xs text-slate-500">{label}{subText ? ` · ${subText}` : ''}</div>
        </div>
      </CardContent>
    </Card>
  );
}

function SentimentPill({ s }) {
  const map = {
    Positive: { label: "Positive", Icon: CheckCircle2, cls: "bg-emerald-50 text-emerald-700" },
    Neutral: { label: "Neutral", Icon: Clock, cls: "bg-slate-50 text-slate-700" },
    Negative: { label: "Negative", Icon: AlertCircle, cls: "bg-amber-50 text-amber-700" },
  };
  const { label, Icon, cls } = map[s] || map.Neutral;
  return (
    <span className={`inline-flex items-center gap-1 rounded-full px-2 py-1 text-xs ${cls}`}>
      <Icon className="h-3.5 w-3.5" /> {label}
    </span>
  );
}

function DraftReplyCard({ record }) {
  const [draft, setDraft] = useState(composeDraftReply({ ...record, entities: record.entities, sentiment: record.sentiment, priority: record.priority }));
  const [approved, setApproved] = useState(false);

  return (
    <Card>
      <CardHeader>
        <CardTitle>AI Draft Response</CardTitle>
      </CardHeader>
      <CardContent className="space-y-3">
        <div className="text-xs text-slate-500">This draft is prioritized based on urgency and grounded with relevant KB snippets.</div>
        <Textarea className="min-h-[260px]" value={draft} onChange={(e) => setDraft(e.target.value)} />
        <div className="flex items-center justify-between gap-2">
          <div className="flex items-center gap-2 text-xs text-slate-500">
            <Checkbox id="approve" checked={approved} onCheckedChange={(v) => setApproved(Boolean(v))} />
            <label htmlFor="approve">Mark as approved</label>
          </div>
          <div className="flex gap-2">
            <Button variant="outline" onClick={() => setDraft(composeDraftReply(record))}>Regenerate</Button>
            <Button disabled={!approved} onClick={() => alert("Sent! (stub)\n\n" + draft)}>
              Send Reply
            </Button>
          </div>
        </div>
      </CardContent>
    </Card>
  );
}
