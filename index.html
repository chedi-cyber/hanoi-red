// components/ReservationEngine.tsx
'use client';

import React, { useState, ChangeEvent, FormEvent } from 'react';

interface FormData {
  name: string;
  email: string;
  phone: string;
  date: string;
  time: string;
  guests: number;
  notes: string;
}

interface FormErrors {
  name?: string;
  email?: string;
  phone?: string;
  date?: string;
  time?: string;
}

export default function ReservationEngine() {
  // --- INITIAL STATES ---
  const today = new Date().toISOString().split('T')[0];
  
  const [formData, setFormData] = useState<FormData>({
    name: '',
    email: '',
    phone: '',
    date: today,
    time: '18:00',
    guests: 2,
    notes: ''
  });

  const [errors, setErrors] = useState<FormErrors>({});
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [isSuccess, setIsSuccess] = useState(false);

  // --- TIME SLOTS (Lunch & Dinner Blocks) ---
  const timeSlots = [
    '11:30', '12:00', '12:30', '13:00', '13:30', // Lunch
    '17:30', '18:00', '18:30', '19:00', '19:30', '20:00', '20:30', '21:00' // Dinner
  ];

  // --- VALIDATION CORE ENGINE ---
  const validateField = (name: keyof FormData, value: any): string => {
    switch (name) {
      case 'name':
        return value.trim().length < 2 ? 'Name must be at least 2 characters long' : '';
      case 'email':
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        return !emailRegex.test(value) ? 'Please enter a valid email address' : '';
      case 'phone':
        const phoneRegex = /^[+]*[(]{0,1}[0-9]{1,4}[)]{0,1}[-\s\./0-9]*$/;
        return value.trim().length < 6 || !phoneRegex.test(value) ? 'Please enter a valid phone number' : '';
      case 'date':
        return value < today ? 'Reservations cannot be booked in the past' : '';
      default:
        return '';
    }
  };

  // --- INTERACTION HANDLERS ---
  const handleChange = (e: ChangeEvent<HTMLInputElement | HTMLSelectElement | HTMLTextAreaElement>) => {
    const { name, value } = e.target;
    const resolvedValue = name === 'guests' ? parseInt(value, 10) : value;

    setFormData(prev => ({ ...prev, [name]: resolvedValue }));
    
    // Clear error inline as user types/fixes it
    const fieldError = validateField(name as keyof FormData, resolvedValue);
    setErrors(prev => ({ ...prev, [name]: fieldError }));
  };

  const handleGuestChange = (factor: number) => {
    const currentGuests = formData.guests;
    const target = currentGuests + factor;
    if (target >= 1 && target <= 12) {
      setFormData(prev => ({ ...prev, guests: target }));
    }
  };

  const handleSubmit = async (e: FormEvent) => {
    e.preventDefault();
    
    // Scan all variables prior to execution hook
    const currentErrors: FormErrors = {};
    (Object.keys(formData) as Array<keyof FormData>).forEach(key => {
      const errorMsg = validateField(key, formData[key]);
      if (errorMsg) currentErrors[key] = errorMsg;
    });

    if (Object.keys(currentErrors).values().next().value) {
      setErrors(currentErrors);
      return;
    }

    setIsSubmitting(true);

    // Mock API latency network payload delay (1.5s)
    await new Promise(resolve => setTimeout(resolve, 1500));
    
    setIsSubmitting(false);
    setIsSuccess(true);
  };

  return (
    <div className="w-full max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
      
      {/* SECTION TITLE */}
      <div className="text-center mb-12">
        <span className="text-xs font-bold uppercase tracking-[0.3em] text-luxury-gold">
          Secure Your Table
        </span>
        <h2 className="mt-2 text-3xl font-extrabold tracking-tight text-white sm:text-5xl">
          Table Reservation
        </h2>
        <p className="mt-4 mx-auto max-w-xl text-sm text-luxury-textMuted">
          Book instantly. For corporate lunch groups larger than 12, please reach out via phone.
        </p>
      </div>

      {/* RENDER VIEW CONTROLLER */}
      <div className="bg-luxury-card border border-white/5 rounded-sm p-6 sm:p-10 shadow-2xl backdrop-blur-sm relative overflow-hidden">
        <div className="absolute top-0 left-0 h-[2px] w-full bg-gradient-to-r from-transparent via-luxury-gold to-transparent" />
        
        {isSuccess ? (
          /* SUCCESS PANEL */
          <div className="text-center py-12 px-4 animate-fadeIn">
            <div className="mx-auto flex h-16 w-16 items-center justify-center rounded-full bg-luxury-gold/10 border border-luxury-gold mb-6">
              <svg className="h-8 w-8 text-luxury-gold" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M5 13l4 4L19 7" />
              </svg>
            </div>
            <h3 className="text-2xl font-bold tracking-wide text-white">Reservation Requested</h3>
            <p className="mt-3 text-sm text-luxury-textMuted max-w-md mx-auto leading-relaxed">
              Thank you, <span className="text-white font-medium">{formData.name}</span>. We have blocked space for <span className="text-white font-medium">{formData.guests} guests</span> on <span className="text-white font-medium">{formData.date}</span> at <span className="text-white font-medium">{formData.time}</span>. A confirmation statement has been sent to your email.
            </p>
            <button
              onClick={() => { setIsSuccess(false); setFormData(prev => ({ ...prev, name: '', email: '', phone: '', notes: '' })); }}
              className="mt-8 border border-white/10 px-6 py-2.5 text-xs font-semibold uppercase tracking-widest text-luxury-textMuted hover:text-luxury-gold hover:border-luxury-gold/50 transition-all rounded-sm"
            >
              Book Another Table
            </button>
          </div>
        ) : (
          /* SYSTEM SCHEDULER INTERACTIVE FORM */
          <form onSubmit={handleSubmit} className="space-y-6">
            
            {/* ROW 1: DYNAMIC GUEST SELECTION */}
            <div className="bg-black/40 border border-white/5 p-4 rounded-sm flex flex-col sm:flex-row items-center justify-between gap-4">
              <div>
                <label className="block text-xs font-bold uppercase tracking-widest text-white">Number of Guests</label>
                <span className="text-xs text-luxury-textMuted">Adjust allocation using toggles</span>
              </div>
              <div className="flex items-center space-x-4 bg-luxury-bg border border-white/10 p-1.5 rounded-sm">
                <button
                  type="button"
                  onClick={() => handleGuestChange(-1)}
                  disabled={formData.guests <= 1}
                  className="h-10 w-10 flex items-center justify-center text-xl font-bold bg-white/5 hover:bg-white/10 text-white disabled:opacity-20 disabled:pointer-events-none transition-colors rounded-sm"
                >
                  —
                </button>
                <span className="text-lg font-bold text-luxury-gold w-12 text-center select-none">
                  {formData.guests}
                </span>
                <button
                  type="button"
                  onClick={() => handleGuestChange(1)}
                  disabled={formData.guests >= 12}
                  className="h-10 w-10 flex items-center justify-center text-xl font-bold bg-white/5 hover:bg-white/10 text-white disabled:opacity-20 disabled:pointer-events-none transition-colors rounded-sm"
                >
                  +
                </button>
              </div>
            </div>

            {/* ROW 2: DATETIME FIELDS */}
            <div className="grid gap-6 sm:grid-cols-2">
              <div>
                <label htmlFor="date" className="block text-xs font-bold uppercase tracking-widest text-luxury-textMuted mb-2">Preferred Date</label>
                <input
                  type="date"
                  id="date"
                  name="date"
                  min={today}
                  value={formData.date}
                  onChange={handleChange}
                  className={`w-full bg-black border ${errors.date ? 'border-rose-500 focus:border-rose-500' : 'border-white/10 focus:border-luxury-gold'} px-4 py-3 text-sm text-white focus:outline-none transition-colors rounded-sm`}
                  required
                />
                {errors.date && <p className="mt-1.5 text-[11px] font-medium tracking-wide text-rose-400">{errors.date}</p>}
              </div>

              <div>
                <label htmlFor="time" className="block text-xs font-bold uppercase tracking-widest text-luxury-textMuted mb-2">Available Time Slot</label>
                <select
                  id="time"
                  name="time"
                  value={formData.time}
                  onChange={handleChange}
                  className="w-full bg-black border border-white/10 focus:border-luxury-gold px-4 py-3 text-sm text-white focus:outline-none transition-colors rounded-sm appearance-none"
                  style={{ backgroundImage: 'url("data:image/svg+xml,%3csvg xmlns=\'http://www.w3.org/2000/svg\' fill=\'none\' viewBox=\'0 0 24 24\' stroke=\'%23A0A0A0\'%3e%3cpath stroke-linecap=\'round\' stroke-linejoin=\'round\' stroke-width=\'2\' d=\'M19 9l-7 7-7-7\'/%3e%3c/svg%3e")', backgroundPosition: 'right 1rem center', backgroundSize: '1rem', backgroundRepeat: 'no-repeat' }}
                >
                  {timeSlots.map(slot => (
                    <option key={slot} value={slot} className="bg-luxury-card">{slot}</option>
                  ))}
                </select>
              </div>
            </div>

            {/* ROW 3: CLIENT DISCOVERY PERSONAL INFO */}
            <div className="grid gap-6 sm:grid-cols-3">
              <div>
                <label htmlFor="name" className="block text-xs font-bold uppercase tracking-widest text-luxury-textMuted mb-2">Full Name</label>
                <input
                  type="text"
                  id="name"
                  name="name"
                  value={formData.name}
                  onChange={handleChange}
                  placeholder="e.g. John Doe"
                  className={`w-full bg-black border ${errors.name ? 'border-rose-500 focus:border-rose-500' : 'border-white/10 focus:border-luxury-gold'} px-4 py-3 text-sm text-white placeholder-neutral-700 focus:outline-none transition-colors rounded-sm`}
                  required
                />
                {errors.name && <p className="mt-1.5 text-[11px] font-medium tracking-wide text-rose-400">{errors.name}</p>}
              </div>

              <div>
                <label htmlFor="email" className="block text-xs font-bold uppercase tracking-widest text-luxury-textMuted mb-2">Email Address</label>
                <input
                  type="email"
                  id="email"
                  name="email"
                  value={formData.email}
                  onChange={handleChange}
                  placeholder="john@example.com"
                  className={`w-full bg-black border ${errors.email ? 'border-rose-500 focus:border-rose-500' : 'border-white/10 focus:border-luxury-gold'} px-4 py-3 text-sm text-white placeholder-neutral-700 focus:outline-none transition-colors rounded-sm`}
                  required
                />
                {errors.email && <p className="mt-1.5 text-[11px] font-medium tracking-wide text-rose-400">{errors.email}</p>}
              </div>

              <div>
                <label htmlFor="phone" className="block text-xs font-bold uppercase tracking-widest text-luxury-textMuted mb-2">Phone Number</label>
                <input
                  type="tel"
                  id="phone"
                  name="phone"
                  value={formData.phone}
                  onChange={handleChange}
                  placeholder="+49 170 1234567"
                  className={`w-full bg-black border ${errors.phone ? 'border-rose-500 focus:border-rose-500' : 'border-white/10 focus:border-luxury-gold'} px-4 py-3 text-sm text-white placeholder-neutral-700 focus:outline-none transition-colors rounded-sm`}
                  required
                />
                {errors.phone && <p className="mt-1.5 text-[11px] font-medium tracking-wide text-rose-400">{errors.phone}</p>}
              </div>
            </div>

            {/* ROW 4: SECTOR NOTES EXTRA ASSISTANCE */}
            <div>
              <label htmlFor="notes" className="block text-xs font-bold uppercase tracking-widest text-luxury-textMuted mb-2">Special Accommodations (Optional)</label>
              <textarea
                id="notes"
                name="notes"
                rows={3}
                value={formData.notes}
                onChange={handleChange}
                placeholder="Allergies, high chair requests, structural dietary specifications, or anniversary milestones..."
                className="w-full bg-black border border-white/10 focus:border-luxury-gold px-4 py-3 text-sm text-white placeholder-neutral-700 focus:outline-none transition-colors rounded-sm resize-none"
              />
            </div>

            {/* SUBMISSION TRANSITION SYSTEM BUTTON */}
            <div className="pt-4">
              <button
                type="submit"
                disabled={isSubmitting}
                className="w-full bg-luxury-gold hover:bg-luxury-goldHover disabled:opacity-50 disabled:pointer-events-none text-black text-xs font-bold uppercase tracking-widest py-4 transition-all duration-300 rounded-sm flex items-center justify-center gap-2 shadow-lg shadow-luxury-gold/5"
              >
                {isSubmitting ? (
                  <>
                    <svg className="animate-spin h-4 w-4 text-black" fill="none" viewBox="0 0 24 24">
                      <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4" />
                      <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z" />
                    </svg>
                    Processing Placement...
                  </>
                ) : (
                  'Confirm Reservation Booking'
                )}
              </button>
            </div>
          </form>
        )}
      </div>
    </div>
  );
}
