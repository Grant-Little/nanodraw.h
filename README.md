## nanodraw.h

nanodraw.h is a simple 2D graphics library. It is written in C99 as an STB-style single header library and uses OpenGL. If you want to draw 2D graphics to the screen, nanodraw.h is one way you could do it.

It's lighter than SDL and Raylib. It removes any need for GLAD. It's window-system agnostic. It saves you from having to deal with OpenGL bs or--even worse--write 600 lines of code to draw triangles on the screen in a somewhat optimized manner.

```c
#include <stdio.h>
#include <glfw3.h>

#define NANODRAW_IMPLEMENTATION
#include "nanodraw.h"

void framebuffer_size_callback(GLFWwindow *window, int width, int height) {
    (void)window;
    nd_update_viewport(width, height);
}

void process_input(GLFWwindow *window) {
    if (glfwGetKey(window, GLFW_KEY_ESCAPE) == GLFW_PRESS) {
        glfwSetWindowShouldClose(window, true);
    }
}

int main() {
    glfwInit();
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);

    GLFWwindow *window = glfwCreateWindow(800, 600, "hello, nanodraw.h", NULL, NULL);
    if (!window) {
        fprintf(stderr, "failed to open window");
        glfwTerminate();
        return -1;
    }

    glfwMakeContextCurrent(window);

    if (!nd_init(800, 600, (nd_Load_Proc)glfwGetProcAddress, NULL)) {
        fprintf(stderr, "failed to init nanodraw");
        glfwTerminate();
        return -1;
    }

    glfwSetFramebufferSizeCallback(window, framebuffer_size_callback);

    float radians = 0;
    float scale = 1.0f;
    float delta = 0.005f;

    while (!glfwWindowShouldClose(window)) {
        process_input(window);

        nd_clear_framebuffer(ND_FRAMEBUFFER_NULL, ND_BLACK);

        nd_draw_rectangle(
            ND_FRAMEBUFFER_NULL,
            ND_BLEND_NONE,
            600, 400,
            200, 200,
            ND_WHITE
        );

        nd_draw_rectangle_4color_cen(
            ND_FRAMEBUFFER_NULL,
            ND_BLEND_NONE,
            400, 300,
            100, 100,
            radians,
            scale,
            ND_RED, ND_GREEN, ND_BLUE, ND_MAGENTA
        );

        nd_draw_string_from_image_font(
            ND_FRAMEBUFFER_NULL,
            ND_BLEND_ALPHA,
            NULL,
            "Hello, nanodraw.h",
            20, 20,
            ND_WHITE,
            4
        );

        if (!nd_submit_draw_queue()) {
            fprintf(stderr, "failed to draw geometry to the screen");
            nd_deinit();
            glfwTerminate();
            return -1;
        }

        glfwSwapBuffers(window);
        glfwPollEvents();
        radians += delta;
        scale = 1.0f + 0.5f * cosf(4.0f * radians);
    }

    nd_deinit();
    glfwTerminate();
    return 0;
}
```

## Why use this over Raylib/SDL/etc?

nanodraw.h has several advantages over traditional 2D graphics libraries:
- It's small (< 1700 LOC, smaller than raylib's header file that has no implementations)
- It only depends on OpenGL and libc
  - You pass in a function to load OpenGL pointers, and everything works
- It has a simple API that you can learn in 10 minutes (only 29 functions in the header section)
- It abstracts away annoying OpenGL details like global state and flipped coordinates that remain in other libraries
  - Raylib will draw things upside down when you draw to a texture
  - In SDL, if you want to draw a blue rectangle, you have to bind the color blue and *then* draw a rectangle
