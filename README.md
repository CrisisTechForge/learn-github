# learn-github

export default function BanUserSystemFlow() {
  return (
    <div className="min-h-screen bg-white text-[#2f2f2f] p-6 md:p-10 space-y-10">
      {/* Title */}
      <header className="flex flex-col gap-2">
        <h1 className="text-3xl md:text-4xl font-bold tracking-tight">BAN USER SYSTEM — CUSTOMER APP • FIXER APP • BACKOFFICE</h1>
        <p className="text-sm md:text-base opacity-80">Realtime force-logout, login blocking, admin ban/unban, and status checks. 24CARFIX palette — Orange #ff6b00 • Dark Gray #2f2f2f • White</p>
      </header>

      {/* Legend */}
      <section className="grid md:grid-cols-4 gap-4">
        <div className="rounded-2xl p-4 border shadow-sm">
          <h3 className="font-semibold">Legend</h3>
          <ul className="mt-2 text-sm space-y-1">
            <li><span className="inline-block w-3 h-3 bg-[#ff6b00] rounded-sm mr-2"/>Action</li>
            <li><span className="inline-block w-3 h-3 bg-black/80 rounded-sm mr-2"/>Process</li>
            <li><span className="inline-block w-3 h-3 bg-gray-300 rounded-sm mr-2"/>Data</li>
            <li><span className="inline-block w-3 h-3 bg-blue-500 rounded-sm mr-2"/>Event</li>
          </ul>
        </div>
        <div className="rounded-2xl p-4 border shadow-sm col-span-3">
          <h3 className="font-semibold">Key Endpoints</h3>
          <pre className="mt-2 text-xs md:text-sm bg-gray-50 p-3 rounded-xl overflow-x-auto">
{`POST   /admin/ban-user     { user_id, reason }
POST   /admin/unban-user   { user_id }
GET    /auth/status        → 200 {active}|403 {banned}
POST   /auth/login         → 200 token | 403 banned

Realtime: ws://.../events  → USER_BANNED, USER_UNBANNED`}
          </pre>
        </div>
      </section>

      {/* Flow 1: Admin → Force Logout */}
      <section className="space-y-6">
        <h2 className="text-2xl font-bold">FLOW A — ADMIN BAN → FORCE LOGOUT (REALTIME)</h2>
        <div className="grid lg:grid-cols-12 gap-4 items-stretch">
          {/* Admin */}
          <Swimlane title="Backoffice Admin" className="lg:col-span-3">
            <Block color="action" title="Select User → BAN" subtitle="UI: Modal ระบุเหตุผล"/>
            <Arrow/>
            <Block color="process" title="POST /admin/ban-user" subtitle="{ user_id, reason }"/>
          </Swimlane>
          {/* Backend */}
          <Swimlane title="Backend API + DB" className="lg:col-span-5">
            <Block color="data" title="DB: users.status = 'banned'" subtitle="ban_reason, banned_at=now()"/>
            <Arrow/>
            <Block color="event" title="Emit USER_BANNED" subtitle="to all sessions of user"/>
            <Arrow/>
            <Block color="process" title="Auth Guard" subtitle="Any token → if banned → 403"/>
          </Swimlane>
          {/* Apps */}
          <Swimlane title="Customer/Fixer App" className="lg:col-span-4">
            <Block color="event" title="on USER_BANNED" subtitle="ws/fcm listener"/>
            <Arrow/>
            <Block color="process" title="Force Logout" subtitle="clear token • reset state"/>
            <Arrow/>
            <Block color="action" title="Show Modal" subtitle="บัญชีถูกระงับ + เหตุผล + ปุ่มติดต่อ"/>
          </Swimlane>
        </div>
      </section>

      {/* Flow 2: Runtime Enforcement */}
      <section className="space-y-6">
        <h2 className="text-2xl font-bold">FLOW B — RUNTIME ENFORCEMENT (ทุก API ถูกบล็อก)</h2>
        <div className="grid lg:grid-cols-12 gap-4 items-stretch">
          <Swimlane title="Customer/Fixer App" className="lg:col-span-4">
            <Block color="action" title="Any API call" subtitle="fetch(..., token)"/>
          </Swimlane>
          <Swimlane title="Backend API" className="lg:col-span-4">
            <Block color="process" title="Middleware: checkAuth()" subtitle="decode token → load user"/>
            <Arrow/>
            <Block color="process" title="if user.status==='banned'" subtitle="return 403 { message, reason }"/>
          </Swimlane>
          <Swimlane title="Customer/Fixer App" className="lg:col-span-4">
            <Block color="process" title="Handle 403 BANNED" subtitle="clear token • navigate('Login')"/>
            <Arrow/>
            <Block color="action" title="Show Modal" subtitle="ข้อความจาก backend"/>
          </Swimlane>
        </div>
      </section>

      {/* Flow 3: Login Attempt while Banned */}
      <section className="space-y-6">
        <h2 className="text-2xl font-bold">FLOW C — LOGIN ขณะถูกแบน</h2>
        <div className="grid lg:grid-cols-12 gap-4 items-stretch">
          <Swimlane title="Customer/Fixer App" className="lg:col-span-4">
            <Block color="action" title="POST /auth/login" subtitle="email/phone + password"/>
          </Swimlane>
          <Swimlane title="Backend Auth" className="lg:col-span-4">
            <Block color="process" title="verify credential" subtitle="find user by identity"/>
            <Arrow/>
            <Block color="process" title="if user.status==='banned'" subtitle="return 403 (no token)"/>
          </Swimlane>
          <Swimlane title="Customer/Fixer App" className="lg:col-span-4">
            <Block color="action" title="Show Modal" subtitle="บัญชีถูกระงับ ติดต่อเจ้าหน้าที่"/>
            <Arrow/>
            <Block color="process" title="Stay on Login" subtitle="ป้องกันการเข้าระบบ"/>
          </Swimlane>
        </div>
      </section>

      {/* Flow 4: Unban */}
      <section className="space-y-6">
        <h2 className="text-2xl font-bold">FLOW D — UNBAN</h2>
        <div className="grid lg:grid-cols-12 gap-4 items-stretch">
          <Swimlane title="Backoffice Admin" className="lg:col-span-3">
            <Block color="action" title="Unban User" subtitle="confirm modal"/>
            <Arrow/>
            <Block color="process" title="POST /admin/unban-user" subtitle="{ user_id }"/>
          </Swimlane>
          <Swimlane title="Backend API + DB" className="lg:col-span-5">
            <Block color="data" title="DB: status='active'" subtitle="unbanned_at=now()"/>
            <Arrow/>
            <Block color="event" title="Emit USER_UNBANNED (optional)" subtitle="for UX refresh"/>
          </Swimlane>
          <Swimlane title="Customer/Fixer App" className="lg:col-span-4">
            <Block color="process" title="Login allowed" subtitle="POST /auth/login → 200 token"/>
            <Arrow/>
            <Block color="action" title="Navigate to Home" subtitle="restore session"/>
          </Swimlane>
        </div>
      </section>

      {/* Pseudocode */}
      <section className="space-y-4">
        <h2 className="text-2xl font-bold">PSEUDOCODE — CORE LOGIC</h2>
        <div className="grid md:grid-cols-2 gap-4">
          <div className="rounded-2xl p-4 border shadow-sm">
            <h3 className="font-semibold">Backend</h3>
            <pre className="mt-2 text-xs md:text-sm bg-gray-50 p-3 rounded-xl overflow-x-auto">
{`// Ban
POST /admin/ban-user
  requireRole('admin')
  db.users.update(user_id, { status:'banned', ban_reason:body.reason, banned_at:now() })
  events.emitToUser(user_id, 'USER_BANNED', { reason: body.reason })
  return 200

// Auth guard (all protected routes)
function checkAuth(req, res, next){
  const user = loadUserFromToken(req)
  if (!user) return res.status(401)
  if (user.status === 'banned')
    return res.status(403).json({ message:'User is banned', reason:user.ban_reason })
  next()
}

// Unban
POST /admin/unban-user
  requireRole('admin')
  db.users.update(user_id, { status:'active', unbanned_at:now() })
  events.emitToUser(user_id, 'USER_UNBANNED')
  return 200`}
            </pre>
          </div>
          <div className="rounded-2xl p-4 border shadow-sm">
            <h3 className="font-semibold">Mobile App</h3>
            <pre className="mt-2 text-xs md:text-sm bg-gray-50 p-3 rounded-xl overflow-x-auto">
{`// Event listener
on('USER_BANNED', (payload) => {
  auth.clear()
  ui.modal({
    title: 'บัญชีของคุณถูกระงับ',
    message: payload.reason ?? 'กรุณาติดต่อเจ้าหน้าที่',
    actions: [{ label:'ติดต่อเจ้าหน้าที่', href:'https://line.me/R/ti/p/@24carfix' }]
  })
  nav.replace('Login')
})

// API interceptor
http.onResponse((res) => {
  if (res.status === 403 && res.data?.message === 'User is banned') {
    auth.clear(); nav.replace('Login')
    ui.toast('บัญชีถูกระงับ: ' + (res.data.reason || 'ติดต่อเจ้าหน้าที่'))
  }
})

// Login
const res = await http.post('/auth/login', creds)
if (res.status === 200) auth.save(res.data.token)
else if (res.status === 403) ui.modal({ title:'บัญชีถูกระงับ', message:res.data.reason })`}
            </pre>
          </div>
        </div>
      </section>

      {/* Modal copy suggestion */}
      <section className="space-y-3">
        <h2 className="text-2xl font-bold">MODAL COPY — แนะนำข้อความ</h2>
        <div className="rounded-2xl p-5 border shadow-sm bg-gradient-to-br from-white to-orange-50">
          <h4 className="font-semibold text-[#ff6b00]">หัวข้อ</h4>
          <p className="text-sm md:text-base">บัญชีของคุณถูกระงับชั่วคราว</p>
          <h4 className="mt-3 font-semibold text-[#ff6b00]">ข้อความ</h4>
          <p className="text-sm md:text-base">บัญชีของคุณถูกระงับเนื่องจากการละเมิดข้อตกลงการใช้งาน<br/>หากต้องการข้อมูลเพิ่มเติม กรุณาติดต่อเจ้าหน้าที่</p>
          <div className="mt-4 flex gap-2">
            <button className="px-4 py-2 rounded-2xl bg-[#ff6b00] text-white shadow">ติดต่อเจ้าหน้าที่</button>
            <button className="px-4 py-2 rounded-2xl border">ปิด</button>
          </div>
        </div>
      </section>

      <footer className="pt-6 text-xs opacity-60">
        Designed for 24CARFIX • Flow-only mock • Adjust copy and endpoints as needed.
      </footer>
    </div>
  )
}

function Swimlane({ title, className = '', children }) {
  return (
    <div className={"rounded-2xl p-4 border shadow-sm bg-white " + className}>
      <h3 className="font-semibold mb-3">{title}</h3>
      <div className="flex flex-col items-stretch gap-3">{children}</div>
    </div>
  )
}

function Block({ title, subtitle, color = 'process' }) {
  const palette = {
    action: 'bg-[#ff6b00] text-white',
    process: 'bg-black/80 text-white',
    data: 'bg-gray-300 text-black',
    event: 'bg-blue-500 text-white'
  }[color]
  return (
    <div className={`rounded-2xl p-3 shadow-sm ${palette}`}>
      <div className="text-sm font-semibold">{title}</div>
      {subtitle && <div className="text-xs opacity-90">{subtitle}</div>}
    </div>
  )
}

function Arrow() {
  return (
    <div className="flex items-center justify-center">
      <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" className="opacity-60">
        <path d="M5 12h14"/>
        <path d="M13 5l7 7-7 7"/>
      </svg>
    </div>
  )
}
