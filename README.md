# VMD-loyalty-club-import React, { useState, useEffect } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { 
  Shield, Zap, Award, ShoppingBag, Users, 
  TrendingUp, CheckCircle, MessageSquare, Flame, Gift 
} from 'lucide-react';

// --- Types & Interfaces ---
interface Mission {
  id: string;
  title: string;
  xp: number;
  completed: boolean;
  type: string;
}

interface RewardItem {
  id: string;
  title: string;
  xpCost: number;
  stock: number;
  category: 'DJ' | 'Repair' | 'Accessory' | 'VIP';
}

export default function VMDLoyaltyDashboard() {
  // User State Mock
  const [user, setUser] = useState({
    name: "Suresh Kumar",
    rank: "Platinum",
    level: 24,
    currentXp: 4200,
    nextLevelXp: 6000,
    points: 1550,
    streak: 5
  });

  const [missions, setMissions] = useState<Mission[]>([
    { id: 'm1', title: 'Check-in Daily at Shop', xp: 150, completed: true, type: 'daily' },
    { id: 'm2', title: 'Share VERMA DJ Video on WhatsApp', xp: 250, completed: false, type: 'daily' },
    { id: 'm3', title: 'Submit a Google Business Review', xp: 500, completed: false, type: 'weekly' },
  ]);

  const [rewards] = useState<RewardItem[]>([
    { id: 'r1', title: '₹2000 Off Next DJ Booking', xpCost: 3000, stock: 5, category: 'DJ' },
    { id: 'r2', title: 'Free Mobile Screen Guard', xpCost: 800, stock: 14, category: 'Accessory' },
    { id: 'r3', title: 'VIP Festival Front-Row Pass', xpCost: 5000, stock: 2, category: 'VIP' },
  ]);

  const [levelUpOverlay, setLevelUpOverlay] = useState(false);

  // Calculate Progress Percentage
  const xpPercentage = (user.currentXp / user.nextLevelXp) * 100;

  // Handle Mission Claim
  const completeMission = (id: string, xpReward: number) => {
    setMissions(prev => prev.map(m => m.id === id ? { ...m, completed: true } : m));
    setUser(prev => {
      const newXp = prev.currentXp + xpReward;
      if (newXp >= prev.nextLevelXp) {
        setLevelUpOverlay(true);
        return {
          ...prev,
          level: prev.level + 1,
          currentXp: newXp - prev.nextLevelXp,
          rank: prev.level + 1 >= 25 ? "Diamond" : prev.rank,
          points: prev.points + 500
        };
      }
      return { ...prev, currentXp: newXp };
    });
  };

  return (
    <div className="min-h-screen bg-[#060814] text-slate-100 font-sans selection:bg-cyan-500 selection:text-black overflow-x-hidden relative">
      
      {/* Background Cyber Glows */}
      <div className="absolute top-0 left-1/4 w-96 h-96 bg-blue-600/10 rounded-full blur-[120px] pointer-events-none" />
      <div className="absolute bottom-10 right-1/4 w-96 h-96 bg-purple-600/10 rounded-full blur-[120px] pointer-events-none" />

      {/* --- LEVEL UP FULLSCREEN MODAL --- */}
      <AnimatePresence>
        {levelUpOverlay && (
          <motion.div 
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            className="fixed inset-0 z-50 flex flex-col items-center justify-center bg-black/90 backdrop-blur-md"
            onClick={() => setLevelUpOverlay(false)}
          >
            <motion.div 
              initial={{ scale: 0.3, y: 100 }}
              animate={{ scale: 1, y: 0 }}
              exit={{ scale: 0.3, y: 100 }}
              className="text-center p-8 max-w-md border border-cyan-500/30 rounded-2xl bg-gradient-to-b from-slate-900 via-[#0b112c] to-black shadow-[0_0_50px_rgba(6,182,212,0.2)]"
            >
              <motion.div 
                animate={{ rotate: 360 }}
                transition={{ duration: 10, repeat: Infinity, ease: "linear" }}
                className="w-24 h-24 mx-auto mb-6 flex items-center justify-center rounded-full bg-cyan-500/10 border-2 border-dashed border-cyan-400"
              >
                <Shield className="w-12 h-12 text-cyan-400" />
              </motion.div>
              <h1 className="text-4xl font-black tracking-widest text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 via-blue-500 to-purple-500 mb-2">
                RANK UP
              </h1>
              <p className="text-xl text-slate-300 font-medium mb-4">You reached Level {user.level}!</p>
              <div className="text-xs text-cyan-400 bg-cyan-950/50 border border-cyan-500/30 px-4 py-2 rounded-lg inline-block uppercase tracking-wider mb-6">
                +500 Cash Points Unlocked
              </div>
              <button className="w-full bg-gradient-to-r from-cyan-500 to-blue-600 text-black font-bold py-3 px-6 rounded-xl shadow-lg hover:brightness-110 transition">
                Accept Changes
              </button>
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>

      {/* --- MAIN HEADER --- */}
      <header className="border-b border-slate-800/60 bg-slate-950/40 backdrop-blur-md sticky top-0 z-40 px-6 py-4 flex justify-between items-center">
        <div className="flex items-center gap-3">
          <div className="w-10 h-10 rounded-lg bg-gradient-to-tr from-cyan-500 to-purple-600 flex items-center justify-center font-black tracking-tighter text-black text-xl">
            VMD
          </div>
          <div>
            <h1 className="font-bold tracking-wide text-sm md:text-base">VMD LOYALTY SYSTEM</h1>
            <p className="text-xs text-slate-400">Verma DJ Sound Ecosystem</p>
          </div>
        </div>

        {/* User Quick Stats */}
        <div className="flex items-center gap-4">
          <div className="hidden sm:flex items-center gap-1.5 bg-slate-900 border border-slate-800 px-3 py-1.5 rounded-xl">
            <Flame className="w-4 h-4 text-orange-500 animate-pulse" />
            <span className="text-xs font-semibold text-slate-300">{user.streak} Day Streak</span>
          </div>
          <div className="flex items-center gap-2 bg-gradient-to-r from-purple-950/40 to-slate-900 border border-purple-500/20 px-4 py-1.5 rounded-xl">
            <Gift className="w-4 h-4 text-purple-400" />
            <span className="text-sm font-bold text-purple-300">₹{user.points} <span className="text-xs font-normal text-slate-400">pts</span></span>
          </div>
        </div>
      </header>

      {/* --- DASHBOARD GRID GRID --- */}
      <main className="max-w-7xl mx-auto p-4 md:p-6 grid grid-cols-1 lg:grid-cols-3 gap-6">
        
        {/* LEFT & CENTER: USER STATUS & MISSIONS */}
        <section className="lg:col-span-2 flex flex-col gap-6">
          
          {/* 1. HUNTER PROFILE STATUS CARD */}
          <div className="relative overflow-hidden rounded-2xl border border-slate-800/80 bg-gradient-to-br from-slate-950 via-[#090d22] to-slate-950 p-6 shadow-xl">
            {/* Glossy overlay effect */}
            <div className="absolute top-0 right-0 w-48 h-48 bg-cyan-500/5 rounded-full blur-3xl pointer-events-none" />
            
            <div className="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
              <div>
                <span className="text-xs font-mono uppercase tracking-widest text-cyan-400">Current Hunter Designation</span>
                <h2 className="text-2xl font-black tracking-tight text-white mt-1">{user.name}</h2>
              </div>
              <div className="flex items-center gap-3">
                <div className="px-4 py-1.5 rounded-xl border border-purple-500/30 bg-purple-950/20 text-purple-300 font-mono text-xs font-bold uppercase tracking-wider">
                  Rank: {user.rank}
                </div>
                <div className="w-12 h-12 rounded-xl bg-slate-900 border border-slate-700 flex flex-col items-center justify-center font-mono">
                  <span className="text-[10px] text-slate-500 leading-none">LVL</span>
                  <span className="text-lg font-bold text-cyan-400 leading-none mt-0.5">{user.level}</span>
                </div>
              </div>
            </div>

            {/* EXP PROGRESS BAR */}
            <div>
              <div className="flex justify-between text-xs font-mono mb-2">
                <span className="text-slate-400">XP PROGRESS</span>
                <span className="text-cyan-400 font-bold">{user.currentXp} / {user.nextLevelXp} XP</span>
              </div>
              <div className="w-full h-3 bg-slate-900 border border-slate-800 rounded-full overflow-hidden p-[2px]">
                <motion.div 
                  initial={{ width: 0 }}
                  animate={{ width: `${xpPercentage}%` }}
                  transition={{ duration: 1, ease: "easeOut" }}
                  className="h-full rounded-full bg-gradient-to-r from-blue-500 via-cyan-400 to-purple-500 shadow-[0_0_12px_rgba(34,211,238,0.4)]"
                />
              </div>
            </div>
          </div>

          {/* 2. QUEST / MISSIONS LIST */}
          <div>
            <div className="flex items-center justify-between mb-4">
              <div className="flex items-center gap-2">
                <Zap className="w-5 h-5 text-cyan-400" />
                <h3 className="font-bold text-lg tracking-wide">ACTIVE QUESTS & MISSIONS</h3>
              </div>
              <span className="text-xs text-slate-400 font-mono">Resets Daily</span>
            </div>

            <div className="flex flex-col gap-3">
              {missions.map((mission) => (
                <div 
                  key={mission.id}
                  className={`flex items-center justify-between p-4 rounded-xl border transition ${
                    mission.completed 
                      ? 'border-slate-800 bg-slate-950/30 opacity-60' 
                      : 'border-slate-800 bg-slate-950/60 hover:border-slate-700'
                  }`}
                >
                  <div className="flex items-center gap-3">
                    <div className={`w-8 h-8 rounded-lg flex items-center justify-center border ${
                      mission.completed ? 'border-emerald-500/30 bg-emerald-950/20 text-emerald-400' : 'border-slate-700 bg-slate-900 text-slate-400'
                    }`}>
                      {mission.completed ? <CheckCircle className="w-4 h-4" /> : <TrendingUp className="w-4 h-4" />}
                    </div>
                    <div>
                      <h4 className="text-sm font-medium text-slate-200">{mission.title}</h4>
                      <p className="text-xs text-slate-500 uppercase tracking-wider font-mono mt-0.5">{mission.type} quest</p>
                    </div>
                  </div>

                  <div>
                    {mission.completed ? (
                      <span className="text-xs font-mono text-emerald-400 font-bold bg-emerald-950/30 px-2.5 py-1 rounded-lg border border-emerald-500/20">
                        CLAIMED
                      </span>
                    ) : (
                      <button 
                        onClick={() => completeMission(mission.id, mission.xp)}
                        className="text-xs font-mono font-bold text-black bg-cyan-400 hover:bg-cyan-300 px-3 py-1.5 rounded-lg shadow-lg transition"
                      >
                        +{mission.xp} XP
                      </button>
                    )}
                  </div>
                </div>
              ))}
            </div>
          </div>

        </section>

        {/* RIGHT COLUMN: REWARDS SHOP & ACHIEVEMENTS */}
        <section className="flex flex-col gap-6">
          
          {/* 3. REWARDS SHOP */}
          <div className="rounded-2xl border border-slate-800/80 bg-slate-950/40 p-5">
            <div className="flex items-center gap-2 mb-4">
              <ShoppingBag className="w-5 h-5 text-purple-400" />
              <h3 className="font-bold text-lg tracking-wide">REWARDS STORE</h3>
            </div>

            <div className="flex flex-col gap-3">
              {rewards.map((reward) => (
                <div key={reward.id} className="p-3.5 rounded-xl bg-slate-900/60 border border-slate-800 flex flex-col gap-3">
                  <div className="flex justify-between items-start">
                    <div>
                      <h4 className="text-sm font-semibold text-slate-200">{reward.title}</h4>
                      <p className="text-xs text-slate-500 mt-0.5">Stock Left: {reward.stock}</p>
                    </div>
                    <span className="text-xs px-2 py-0.5 rounded bg-purple-950 text-purple-400 border border-purple-800/50 uppercase font-mono">
                      {reward.category}
                    </span>
                  </div>

                  <div className="flex items-center justify-between pt-2 border-t border-slate-800/60">
                    <span className="text-xs font-mono font-bold text-purple-300">
                      {reward.xpCost} pts
                    </span>
                    <button 
                      disabled={user.points < reward.xpCost}
                      className={`text-xs px-3 py-1.5 rounded-lg font-bold font-mono transition ${
                        user.points >= reward.xpCost
                          ? 'bg-purple-600 text-white hover:bg-purple-500 shadow-md'
                          : 'bg-slate-800 text-slate-500 cursor-not-allowed'
                      }`}
                    >
                      Exchange
                    </button>
                  </div>
                </div>
              ))}
            </div>
          </div>

          {/* 4. BADGES ACHIEVEMENT WALL */}
          <div className="rounded-2xl border border-slate-800/80 bg-slate-950/40 p-5">
            <div className="flex items-center gap-2 mb-4">
              <Award className="w-5 h-5 text-amber-400" />
              <h3 className="font-bold text-lg tracking-wide">UNLOCKED INSIGNIAS</h3>
            </div>

            <div className="grid grid-cols-3 gap-3">
              {[
                { title: "First Sound", active: true, color: "border-cyan-500 text-cyan-400" },
                { title: "Referral King", active: true, color: "border-purple-500 text-purple-400" },
                { title: "Festival Hero", active: false, color: "border-slate-800 text-slate-600" },
              ].map((badge, idx) => (
                <div 
                  key={idx} 
                  className={`flex flex-col items-center justify-center p-3 rounded-xl border aspect-square text-center ${
                    badge.active ? `${badge.color} bg-slate-900/60 shadow-sm` : 'bg-slate-950/20 border-slate-800 opacity-40'
                  }`}
                >
                  <Award className="w-6 h-6 mb-1.5" />
                  <span className="text-[10px] font-medium leading-tight">{badge.title}</span>
                </div>
              ))}
            </div>
          </div>

        </section>
      </main>

      {/* --- RESPONSIVE BOTTOM MOBILE NAV --- */}
      <nav className="fixed bottom-0 left-0 right-0 z-40 bg-slate-950/80 backdrop-blur-lg border-t border-slate-800/80 px-4 py-2 flex justify-around items-center">
        {[
          { label: "Home", icon: <Shield className="w-5 h-5" /> },
          { label: "Quests", icon: <Zap className="w-5 h-5" /> },
          { label: "Shop", icon: <ShoppingBag className="w-5 h-5" /> },
          { label: "Profile", icon: <Users className="w-5 h-5" /> }
        ].map((item, idx) => (
          <button key={idx} className="flex flex-col items-center p-2 text-slate-400 hover:text-cyan-400 transition">
            {item.icon}
            <span className="text-[10px] mt-1 font-mono">{item.label}</span>
          </button>
        ))}
      </nav>
      <div className="h-16" /> {/* Spacer for bottom navigation */}
    </div>
  );
}
