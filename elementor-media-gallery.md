add captions and URL to elementor media gallery
<html>
    <script>
document.addEventListener("DOMContentLoaded", function () {
  document
    .querySelectorAll("#my-image-carousel .swiper-slide")
    .forEach(function (slide) {
      const img = slide.querySelector("img");
      if (!img) return;

      const link = img.getAttribute("alt");

      if (link && link.startsWith("http")) {
        slide.style.cursor = "pointer";

        slide.addEventListener("click", function () {
          window.open(link, "_blank", "noopener");
        });
      }
    });
});
</script>
</html>

css:
#my-image-carousel .swiper-slide {
  position: relative;
}

#my-image-carousel .elementor-image-carousel-caption {
  position: absolute;
  top: 50%;
  left: 50%;
  bottom: auto;
  right: auto;
  transform: translate(-50%, -50%);

  padding: 0;
  background: none;
  color: #000;
  font-size: 20px;
  font-weight: 600;
  text-align: center;
  z-index: 10;
}

#my-image-carousel .swiper-slide img {
  width: 70%;
  display: block;
}

#my-image-carousel .elementor-image-carousel-caption {
  opacity: 0;
  transition: opacity 0.3s ease;
}

#my-image-carousel .swiper-slide:hover .elementor-image-carousel-caption {
  opacity: 1;
}

#my-image-carousel .swiper-slide {
  position: relative;
  overflow: hidden;
}

/* Color overlay */
#my-image-carousel .swiper-slide::before {
  content: "";
  position: absolute;
  inset: 0;
  background: #DCC6C6BD;
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: 1;
}

#my-image-carousel .swiper-slide:hover::before {
  opacity: 1;
}

#my-image-carousel .elementor-image-carousel-caption {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);

  color: #000;
  font-size: 20px;
  font-weight: 600;
  text-align: center;

  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: 2; /* Above overlay */
}

#my-image-carousel .swiper-slide:hover .elementor-image-carousel-caption {
  opacity: 1;
}

#my-image-carousel .swiper-slide a {
  display: block;
  position: relative;
  color: inherit;
}

#my-image-carousel .swiper-slide a:hover {
  text-decoration: none;
}

#my-image-carousel .swiper-slide {
  padding-left: 0 !important;
  padding-right: 0 !important;
}

#my-image-carousel .swiper-wrapper {
  gap: 100px !important;
}

#my-image-carousel .swiper-slide img {
  width: 100%;
  height: 500px; /* change as needed */
  object-fit: cover;
}
