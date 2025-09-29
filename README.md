# EXP4.3-23BCS13917
 Create a concurrent ticket booking system with seat locking mechanism.

const express = require('express');
const bodyParser = require('body-parser');

const app = express();
app.use(bodyParser.json());
const PORT = 3000;

/*
  In-memory data structures.
  Replace these with persistent DB tables for production.
*/

// Seats: array of seat objects { id, label, status: 'available'|'booked' }
const seats = [];
const NUM_SEATS = 30;
for (let i = 1; i <= NUM_SEATS; i++) {
  seats.push({ id: i, label: `Seat-${i}`, status: 'available', booking: null });
}

// Locks: Map<seatId, { userId, expiresAt: timestamp, timer }>
const locks = new Map();

// Bookings: array of { seatId, userId, bookedAt }
const bookings = [];

/* Configuration */
const LOCK_TTL_MS = 30_000; // 30 seconds lock lifetime

/* Helper functions */
function now() {
  return Date.now();
}

function isLocked(seatId) {
  const lock = locks.get(seatId);
  if (!lock) return false;
  if (lock.expiresAt <= now()) {
    // Expired — cleanup synchronously
    clearTimeout(lock.timer);
    locks.delete(seatId);
    return false;
  }
  return true;
}

/* Routes */

// Get all seats + state (available/booked/locked)
app.get('/seats', (req, res) => {
  const result = seats.map(s => {
    const locked = isLocked(s.id);
    const lock = locked ? locks.get(s.id) : null;
    return {
      id: s.id,
      label: s.label,
      status: s.status,
      booking: s.booking,        // null or booking info
      lockedBy: lock ? lock.userId : null,
      lockExpiresAt: lock ? lock.expiresAt : null
    };
  });
  res.json(result);
});

// Lock a seat
// body: { seatId, userId }
app.post('/lock', (req, res) => {
  const { seatId, userId } = req.body;
  if (!seatId || !userId) return res.status(400).json({ message: 'seatId and userId required' });

  const seat = seats.find(s => s.id === seatId);
  if (!seat) return res.status(404).json({ message: 'Seat not found' });
  if (seat.status === 'booked') return res.status(409).json({ message: 'Seat already booked' });

  // Atomic check-and-create lock. No awaits here.
  if (isLocked(seatId)) {
    const lock = locks.get(seatId);
    return res.status(409).json({ message: 'Seat is locked', lockedBy: lock.userId, lockExpiresAt: lock.expiresAt });
  }

  // create lock with timer to auto-release
  const expiresAt = now() + LOCK_TTL_MS;
  const timer = setTimeout(() => {
    // release lock when TTL expires
    const l = locks.get(seatId);
    if (l && l.timer === timer) {
      locks.delete(seatId);
      // (optional) emit notification here
    }
  }, LOCK_TTL_MS);

  locks.set(seatId, { userId, expiresAt, timer });
  res.json({ message: 'Seat locked', seatId, userId, lockExpiresAt: expiresAt });
});

// Unlock a seat manually (client release). body: { seatId, userId }
app.post('/unlock', (req, res) => {
  const { seatId, userId } = req.body;
  if (!seatId || !userId) return res.status(400).json({ message: 'seatId and userId required' });

  const lock = locks.get(seatId);
  if (!lock) return res.status(400).json({ message: 'Seat not locked' });
  if (lock.userId !== userId) return res.status(403).json({ message: 'Only lock owner can unlock' });

  clearTimeout(lock.timer);
  locks.delete(seatId);
  return res.json({ message: 'Lock released' });
});

// Confirm booking: body { seatId, userId }
// Requires the user to hold the lock on the seat.
app.post('/book', (req, res) => {
  const { seatId, userId } = req.body;
  if (!seatId || !userId) return res.status(400).json({ message: 'seatId and userId required' });

  const seat = seats.find(s => s.id === seatId);
  if (!seat) return res.status(404).json({ message: 'Seat not found' });

  // Check already booked
  if (seat.status === 'booked') {
    return res.status(409).json({ message: 'Seat already booked', booking: seat.booking });
  }

  // Validate lock ownership and expiry
  const lock = locks.get(seatId);
  if (!lock || lock.userId !== userId || lock.expiresAt <= now()) {
    // If lock expired, clean up
    if (lock && lock.expiresAt <= now()) {
      clearTimeout(lock.timer);
      locks.delete(seatId);
    }
    return res.status(412).json({ message: 'You must hold a valid lock to book this seat' });
  }

  // All good — perform booking atomically
  clearTimeout(lock.timer); // stop auto-release
  locks.delete(seatId);

  seat.status = 'booked';
  seat.booking = { seatId, userId, bookedAt: new Date().toISOString() };
  bookings.push({ seatId, userId, bookedAt: seat.booking.bookedAt });

  return res.json({ message: 'Seat booked successfully', booking: seat.booking });
});

// View bookings
app.get('/bookings', (req, res) => {
  res.json(bookings);
});

// Admin: force unlock (dangerous) — body: { seatId }
app.post('/admin/force-unlock', (req, res) => {
  const { seatId } = req.body;
  if (!seatId) return res.status(400).json({ message: 'seatId required' });
  const lock = locks.get(seatId);
  if (!lock) return res.status(404).json({ message: 'No lock to remove' });
  clearTimeout(lock.timer);
  locks.delete(seatId);
  return res.json({ message: 'Lock forcefully removed' });
});

// Health check
app.get('/', (req, res) => res.send('Seat Booking API running'));

app.listen(PORT, () => {
  console.log(`Seat Booking API listening on http://localhost:${PORT}`);
});
