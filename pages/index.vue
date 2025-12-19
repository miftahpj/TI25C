<template>
  <div class="font-poppins bg-[#121212] text-[#e0e0e0]">

    <!-- NAVBAR -->
    <header 
      class="sticky top-0 z-50 bg-[#1a1a1a] border-b border-[#333] py-4"
      data-aos="fade-down"
    >
      <div class="max-w-[1200px] mx-auto px-5 flex items-center justify-between">
        <h1 class="text-2xl font-bold">TI 2025</h1>

        <nav class="hidden md:block">
          <ul class="flex space-x-8 font-semibold">
            <li><a href="#about" class="hover:text-[#007bff] pb-1 hover:border-b-2 border-[#007bff] transition">About Us</a></li>
            <li><a href="#structure" class="hover:text-[#007bff] pb-1 hover:border-b-2 border-[#007bff] transition">Structure</a></li>
            <li><a href="#gallery" class="hover:text-[#007bff] pb-1 hover:border-b-2 border-[#007bff] transition">Gallery</a></li>
            <li><a href="#members" class="hover:text-[#007bff] pb-1 hover:border-b-2 border-[#007bff] transition">Members</a></li>
          </ul>
        </nav>
      </div>
    </header>

    <!-- ABOUT SECTION -->
    <section id="about" class="py-20 min-h-[70vh] flex items-center">
      <div class="max-w-[1200px] mx-auto px-5 flex flex-col md:flex-row gap-12 md:gap-16">

        <!-- Left -->
        <div 
          class="flex-1 flex flex-col"
          data-aos="fade-right"
        >
          <h2 class="text-5xl md:text-6xl font-bold leading-tight mb-6">
            We are TI 2025
          </h2>

          <div 
            class="relative max-w-[600px] p-[6px] rounded-lg bg-gradient-to-r from-blue-500 to-purple-600 animate-pulse"
          >
            <img 
              src="/assets/img/2.jpg"
              class="rounded-md w-full"
              alt="Class Photo"
            />
          </div>
        </div>

        <!-- Right -->
        <div 
          class="flex-1 md:pt-28"
          data-aos="fade-left"
        >
          <h3 class="text-3xl font-semibold mb-4">About Us</h3>
          <p class="mb-4">
            Kami adalah mahasiswa Teknik Informatika angkatan 2023 yang bersemangat dalam eksplorasi teknologi dan pemecahan masalah. Dengan fokus pada inovasi dan kolaborasi, kami berkomitmen untuk mengembangkan keterampilan teknis dan soft skill yang relevan dengan industri.
          </p>
          <p>
            Kami percaya bahwa belajar adalah proses yang berkelanjutan, dan kami selalu mencari cara untuk meningkatkan pengetahuan dan kemampuan kami, baik secara individu maupun sebagai tim.
          </p>
        </div>

      </div>
    </section>

    <!-- STRUCTURE SECTION -->
    <section 
      id="structure" 
      class="h-[500px] flex items-center justify-center bg-[#1a1a1a] text-white"
      data-aos="fade-up"
    >
      <h2 class="text-3xl font-semibold">Struktur Kelas (Coming Soon)</h2>
    </section>

    <!-- GALLERY SECTION -->
    <section 
      id="gallery" 
      class="h-[500px] flex items-center justify-center bg-[#121212] text-white"
      data-aos="fade-up"
      data-aos-delay="200"
    >
      <h2 class="text-3xl font-semibold">Album Kegiatan (Coming Soon)</h2>
    </section>

    <!-- MEMBERS SECTION -->
    <section 
      id="members" 
      class="h-[500px] flex items-center justify-center bg-[#1a1a1a] text-white"
      data-aos="fade-up"
      data-aos-delay="400"
    >
      <h2 class="text-3xl font-semibold">Anggota (Coming Soon)</h2>
    </section>

    <!-- FOOTER -->
    <footer class="bg-[#1a1a1a] border-t border-[#333] py-5 text-center mt-10">
      <p>&copy; 2025 Kelas C TI25. All rights reserved.</p>
    </footer>
    <p>
      
            jika kamu tidak bisa memperbaiki bangsa maka, jangan kau memberikan kontribusi untuk merusak bangsa 
    </p>
    <p>
      -BAHLIL SAID
    </p>
  </div>
</template>
