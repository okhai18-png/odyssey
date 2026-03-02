import React, { useState, useEffect } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button"; import { Input } from "@/components/ui/input"; import { motion } from "framer-motion";

export default function LaFemmeHubEvent() { const [form, setForm] = useState({ name: "", email: "" }); const [timeLeft, setTimeLeft] = useState(""); const [spotsLeft, setSpotsLeft] = useState(20);

useEffect(() => { const eventDate = new Date("May 23, 2026 13:00:00").getTime(); const interval = setInterval(() => { const now = new Date().getTime(); const distance = eventDate - now;

if (distance < 0) {
    clearInterval(interval);
    setTimeLeft("Event Started");
    return;
  }

  const days = Math.floor(distance / (1000 * 60 * 60 * 24));
  const hours = Math.floor((distance / (1000 * 60 * 60)) % 24);
  const minutes = Math.floor((distance / 1000 / 60) % 60);

  setTimeLeft(`${days}d ${hours}h ${minutes}m`);
}, 1000);

return () => clearInterval(interval);

}, []);

const handleChange = (e) => { setForm({ ...form, [e.target.name]: e.target.value }); };

const handleSubmit = () => { alert("Redirecting to secure payment..."); window.location.href = "https://buy.stripe.com/test_payment_link"; };

return ( <div className="min-h-screen bg-gradient-to-b from-pink-100 via-white to-pink-50 p-6 flex flex-col items-center">

{/* Hero Section */}
  <motion.div
    initial={{ opacity: 0, y: -30 }}
    animate={{ opacity: 1, y: 0 }}
    className="text-center mb-10 max-w-xl"
  >
    <h1 className="text-5xl font-extrabold mb-3">🌸 Bloom & Brunch</h1>
    <p className="italic text-lg">A Spring-Bloom Experience</p>
    <p className="mt-2 text-md">Hosted by <strong>La Femme Hub</strong></p>

    <p className="mt-4 text-gray-600">
      A curated experience for women to connect, grow, and embrace their soft life era in an elegant and inspiring atmosphere.
    </p>
  </motion.div>

  {/* Countdown & Urgency */}
  <div className="mb-8 text-center">
    <p className="text-lg">⏳ Event starts in</p>
    <p className="text-2xl font-semibold">{timeLeft}</p>
    <p className="mt-2 text-sm text-red-500 font-medium">Only {spotsLeft} spots left</p>
  </div>

  {/* Event Details */}
  <Card className="w-full max-w-xl mb-6 shadow-2xl rounded-2xl">
    <CardContent className="p-6 text-center">
      <h2 className="text-2xl font-semibold mb-3">Event Details</h2>
      <p>📅 Saturday, 23rd May 2026</p>
      <p>⏰ 13:00 – 17:00</p>
      <p>📍 Entrada 200, Amsterdam</p>
    </CardContent>
  </Card>

  {/* Experience */}
  <Card className="w-full max-w-xl mb-6 shadow-2xl rounded-2xl">
    <CardContent className="p-6 text-center">
      <h2 className="text-2xl font-semibold mb-4">What You’ll Experience</h2>
      <ul className="text-left space-y-2">
        <li>🍽 Luxury brunch dining experience</li>
        <li>🥂 Elegant ambiance & premium setup</li>
        <li>👯‍♀️ Networking with like-minded women</li>
        <li>💬 Meaningful conversations & connection</li>
        <li>📸 Aesthetic photo moments</li>
        <li>✨ Personal growth & empowerment</li>
      </ul>
    </CardContent>
  </Card>

  {/* Dress Code */}
  <Card className="w-full max-w-xl mb-6 shadow-2xl rounded-2xl">
    <CardContent className="p-6 text-center">
      <h2 className="text-2xl font-semibold mb-3">Dress Code</h2>
      <p className="italic">Soft, Elegant & Feminine</p>
      <p className="mt-2 text-sm text-gray-600">
        Think florals, neutrals, pastels — come ready to bloom 🌸
      </p>
    </CardContent>
  </Card>

  {/* Ticket */}
  <Card className="w-full max-w-xl mb-6 shadow-2xl rounded-2xl">
    <CardContent className="p-6 text-center">
      <h2 className="text-2xl font-semibold mb-3">Ticket</h2>
      <p className="text-3xl font-bold">€35</p>
      <p className="mt-1 text-gray-600">Limited seats available</p>
    </CardContent>
  </Card>

  {/* RSVP + Payment */}
  <Card className="w-full max-w-xl shadow-2xl rounded-2xl">
    <CardContent className="p-6">
      <h2 className="text-2xl font-semibold mb-4 text-center">Secure Your Spot</h2>

      <div className="flex flex-col gap-3">
        <Input placeholder="Your Name" name="name" onChange={handleChange} />
        <Input placeholder="Your Email" name="email" onChange={handleChange} />

        <Button className="mt-4 text-lg" onClick={handleSubmit}>
          Pay & Reserve
        </Button>
      </div>

      <p className="text-center mt-4 text-sm">RSVP: 0684478258</p>
    </CardContent>
  </Card>

  {/* Footer */}
  <div className="mt-10 text-center max-w-md">
    <p className="italic">Come as you are, leave inspired 🌸✨</p>
    <p className="text-sm mt-2 text-gray-500">
      La Femme Hub — A community for women to connect, grow and thrive
    </p>
  </div>
</div>

); }