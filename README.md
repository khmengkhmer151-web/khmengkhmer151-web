export default function SeakVirakGithubUI() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-black via-gray-900 to-gray-800 text-white flex items-center justify-center p-6">
      <div className="max-w-4xl w-full grid md:grid-cols-2 gap-6">
        {/* Profile Card */}
        <div className="bg-gray-900/80 backdrop-blur-xl rounded-3xl shadow-2xl p-8 border border-gray-700">
          <div className="flex flex-col items-center text-center">
            <img
              src="https://avatars.githubusercontent.com/u/9919?s=200&v=4"
              alt="Profile"
              className="w-32 h-32 rounded-full border-4 border-green-400 shadow-lg"
            />

            <h1 className="text-4xl font-bold mt-6">Seak Virak</h1>
            <p className="text-gray-400 mt-2">Frontend Developer • Python Learner • UI Designer</p>

            <div className="flex gap-4 mt-6">
              <button className="px-5 py-2 rounded-2xl bg-green-500 hover:bg-green-600 transition-all duration-300 shadow-lg">
                Follow
              </button>

              <button className="px-5 py-2 rounded-2xl border border-gray-600 hover:bg-gray-800 transition-all duration-300">
                Message
              </button>
            </div>
          </div>
        </div>

        {/* About Section */}
        <div className="bg-gray-900/80 backdrop-blur-xl rounded-3xl shadow-2xl p-8 border border-gray-700 flex flex-col justify-between">
          <div>
            <h2 className="text-2xl font-semibold mb-4 text-green-400">About Me</h2>

            <p className="text-gray-300 leading-7">
              Hi 👋 I'm <span className="text-green-400 font-semibold">Seak Virak</span>.
              I love building modern websites, learning Python, and creating cool UI designs.
            </p>

            <div className="mt-6 space-y-4">
              <div className="bg-gray-800 p-4 rounded-2xl">
                <h3 className="font-semibold text-lg">💻 Skills</h3>
                <p className="text-gray-400 mt-2">HTML, CSS, JavaScript, React, Python</p>
              </div>

              <div className="bg-gray-800 p-4 rounded-2xl">
                <h3 className="font-semibold text-lg">🚀 Goals</h3>
                <p className="text-gray-400 mt-2">Become a Full Stack Developer and build amazing apps.</p>
              </div>
            </div>
          </div>

          <div className="mt-8 text-center text-gray-500 text-sm">
            © 2026 Seak Virak • GitHub UI Concept
          </div>
        </div>
      </div>
    </div>
  )
}
