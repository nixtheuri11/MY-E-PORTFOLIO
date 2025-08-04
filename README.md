# MY-E-PORTFOLIO
import React from "react";

export default function Portfolio() {
  return (
    <main className="bg-white text-gray-900 min-h-screen font-sans p-4 md:p-10">
      <header className="text-center mb-12">
        <h1 className="text-4xl md:text-5xl font-bold">Nickson Theuri</h1>
        <p className="text-lg mt-2 text-gray-600">
          Aspiring Cybersecurity Professional | SOC & Help Desk Enthusiast
        </p>
      </header>

      <section className="mb-12">
        <h2 className="text-2xl font-semibold mb-4">About Me</h2>
        <p className="text-gray-800">
          Hi, I'm Nickson — a young tech enthusiast from Kenya passionate about
          cybersecurity and technology. I’m currently pursuing a career in
          cybersecurity, particularly in SOC (Security Operations Center) roles
          and help desk support as I continue adding certifications.
        </p>
        <p className="text-gray-800 mt-2">
          I enjoy solving technical problems, exploring security tools, and
          contributing to open-source projects. My GitHub contains a growing
          collection of embedded systems demos and academic projects,
          reflecting my commitment to learning and hands-on experience.
        </p>
      </section>

      <section className="mb-12">
        <h2 className="text-2xl font-semibold mb-4">Featured Projects</h2>
        <ul className="space-y-4">
          <li>
            <strong>Smartwatch GUI for Lilygo:</strong> Arduino + LVGL GUI to
            build a functional smartwatch interface.
          </li>
          <li>
            <strong>Odometer Display on TFT Screen:</strong> Display project
            using C/C++ for embedded systems.
          </li>
          <li>
            <strong>Software Engineering Git Assignments:</strong> Version
            control, pull requests, and GitHub workflows.
          </li>
        </ul>
      </section>

      <section className="mb-12">
        <h2 className="text-2xl font-semibold mb-4">Technical Skills</h2>
        <ul className="list-disc list-inside text-gray-800">
          <li>Git, GitHub, Arduino, C/C++, LVGL</li>
          <li>SOC Operations, Threat Detection, Help Desk Support</li>
          <li>Wireshark (beginner), ZAP Proxy, Linux (terminal basics)</li>
        </ul>
      </section>

      <section className="mb-12">
        <h2 className="text-2xl font-semibold mb-4">Contact</h2>
        <p className="text-gray-800">
          GitHub: <a className="text-blue-600" href="https://github.com/nixtheuri11" target="_blank">github.com/nixtheuri11</a>
        </p>
        <p className="text-gray-800">
          Email: <em>(Add your email if you want it public)</em>
        </p>
        <p className="text-gray-800">
          LinkedIn: <em>(Optional — add if you'd like it linked)</em>
        </p>
      </section>

      <footer className="text-center text-sm text-gray-500">
        &copy; {new Date().getFullYear()} Nickson Theuri. All rights reserved.
      </footer>
    </main>
  );
}

