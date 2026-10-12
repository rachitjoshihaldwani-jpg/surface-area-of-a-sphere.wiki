# INTRODUCTION

A sphere is a three-dimensional geometric shape commonly used in mathematics, physics, engineering, and computer graphics. Calculating the surface area of a sphere is a useful beginner programming exercise that helps you understand mathematical formulas, variables, user input, and arithmetic operations.

In this article, we will learn how to calculate the [surface area of a sphere](https://www.tpointtech.com/program-to-find-the-surface-area-of-the-sphere) using a simple formula and implement it in C.

**What Is a Sphere?**

A sphere is a three-dimensional object in which every point on its surface is at the same distance from its center. This distance is called the radius.

Examples of approximately spherical objects include balls, globes, and bubbles.

**Formula to Calculate the Surface Area of a Sphere**

The surface area of a sphere is calculated using the following formula:

Surface Area = 4 × π × r²

Where:

π (Pi): A mathematical constant approximately equal to 3.14159.

r: The radius of the sphere.

r²: The radius multiplied by itself.

Surface Area: The total area covering the outside of the sphere.

For example, if the radius of a sphere is 5 cm:

Surface Area = 4 × π × 5²

Surface Area = 4 × 3.14159 × 25

Surface Area ≈ 314.16 cm²

Therefore, the surface area of the sphere is approximately 314.16 square centimeters.

**C Program to Find the Surface Area of a Sphere**

Let's write a C program that accepts the radius from the user and calculates the surface area.

#include <stdio.h>

int main() {
    float radius, surfaceArea;
    const float PI = 3.14159f;

    printf("Enter the radius of the sphere: ");
    scanf("%f", &radius);

    surfaceArea = 4 * PI * radius * radius;

    printf("Surface area of the sphere = %.2f\n",
           surfaceArea);

    return 0;
}

Output

Enter the radius of the sphere: 5
Surface area of the sphere = 314.16

The program takes the radius as input, applies the mathematical formula, and displays the calculated surface area with two decimal places.

**Explanation of the Program**

Let's understand the important parts of the code.

**1. Include the header file**

#include <stdio.h>

The stdio.h header file provides standard input and output functions, including printf() and scanf().

**2. Declare the variables**

float radius, surfaceArea;
const float PI = 3.14159f;

The radius variable stores the sphere's radius, while surfaceArea stores the calculated result. The constant PI represents the approximate value of pi.

**3. Accept the radius**

scanf("%f", &radius);

The scanf() function reads the radius entered by the user and stores it in the radius variable.

**4. Calculate the surface area**

surfaceArea = 4 * PI * radius * radius;

This statement implements the formula (4\pi r^2). Multiplying the radius by itself calculates its square.

**5. Display the result**

printf("Surface area of the sphere = %.2f\n",
       surfaceArea);

The printf() function displays the result. The format specifier %.2f prints the value to two decimal places.

**Algorithm to Find the Surface Area**

The algorithm follows these simple steps:

* Start the program.

* Declare variables for the radius and surface area.

* Initialize the value of pi.

* Read the radius from the user.

* Calculate the surface area using the formula (4\pi r^2).

* Display the result.

* End the program.

**Conclusion**

Finding the surface area of a sphere is a straightforward programming problem that combines geometry with basic C programming concepts. By using the formula Surface Area = 4 × π × r², we can calculate the result with only a few lines of code.

This example helps beginners practice variables, constants, user input, arithmetic operations, and formatted output.
