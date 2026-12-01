# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 1 / 12/26
# Register no. 212224040003
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:

## Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.


# PROJECT TITLE
Persona Pattern as a Programmer for AI-Based Smart Traffic Light Control

# AIM 

To use the Persona Pattern in prompt engineering to generate Python, C and Java programs for an automatic traffic light control system based on vehicle crowd density, using multiple AI tools, and evaluate the generated code based on quality, accuracy, debugging, optimisation and complexity.

# PROBLEM STATEMENT

Traditional traffic lights operate using fixed time intervals, regardless of the number of vehicles waiting at each road. This results in unnecessary waiting time, traffic congestion and fuel wastage.

The proposed system automatically changes traffic signal timings according to the number of vehicles detected on each road. The road with higher vehicle density receives a longer green signal duration, while roads with lower density receive shorter durations.

# SYSTEM REQUIREMENT

Four-way traffic junction.



Vehicle density detection using cameras or sensors.



Python for vehicle detection and processing.



C for microcontroller-based signal control.



Java for traffic monitoring and control application.



Automatic green, yellow and red signal switching.



Minimum and maximum green signal timing.

# PROMPT

Act as a professional AI engineer, traffic management system developer and experienced programmer.

I am developing an AI-based smart traffic light control system. The system should automatically change traffic signal timings according to the vehicle density on four different roads.

Develop the application in Python, C and Java separately.

Requirements:
1. Accept vehicle counts from four roads.
2. Identify which road has the highest vehicle density.
3. Assign green signal priority to the road with the highest density.
4. Allocate green signal duration according to vehicle count.
5. Maintain minimum and maximum signal timing.
6. Ensure that two conflicting roads never receive green signals simultaneously.
7. Include input validation and emergency handling.
8. Explain the algorithm, identify bugs, optimise the code, analyse time and space complexity, and generate unit test cases.

# PYTHON CODE 
```
roads = {
    "North": 0,
    "South": 0,
    "East": 0,
    "West": 0
}

MIN_GREEN = 10
MAX_GREEN = 60

for road in roads:
    roads[road] = int(input(
        f"Enter vehicle count for {road}: "
    ))

if any(count < 0 for count in roads.values()):
    print("Invalid vehicle count")

else:
    priority_road = max(roads, key=roads.get)

    green_time = min(
        MAX_GREEN,
        max(MIN_GREEN, roads[priority_road] * 2)
    )

    print("Priority Road:", priority_road)
    print("Green Signal:", green_time, "seconds")
    print("Other roads: Red Signal")
```

### OUTPUT 

Enter vehicle count for North: 40

Enter vehicle count for South: 10

Enter vehicle count for East: 20

Enter vehicle count for West: 5

Priority Road: North

Green Signal: 60 seconds

Other roads: Red Signal



# JAVA CODE 
```
import java.util.Scanner;

public class SmartTraffic {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String[] roads = {
            "North", "South", "East", "West"
        };

        int[] vehicles = new int[4];

        int max = -1;
        int priority = 0;

        for (int i = 0; i < 4; i++) {
            System.out.print(
                "Enter vehicles for " + roads[i] + ": "
            );

            vehicles[i] = sc.nextInt();

            if (vehicles[i] < 0) {
                System.out.println("Invalid input");
                sc.close();
                return;
            }

            if (vehicles[i] > max) {
                max = vehicles[i];
                priority = i;
            }
        }

        int greenTime = Math.max(
            10, Math.min(60, max * 2)
        );

        System.out.println(
            "Priority Road: " + roads[priority]
        );

        System.out.println(
            "Green Signal: " + greenTime + " seconds"
        );

        sc.close();
    }
}
```

### OUTPUT

Enter vehicles for North: 10

Enter vehicles for South: 15

Enter vehicles for East: 60

Enter vehicles for West: 20


Priority Road: East

Green Signal: 60 seconds


 # C CODE
```
#include <stdio.h>

int main() {
    int vehicles[4];
    char *roads[] = {
        "North", "South", "East", "West"
    };

    int max = -1;
    int priority = 0;
    int greenTime;

    for (int i = 0; i < 4; i++) {
        printf("Enter vehicles for %s: ", roads[i]);

        if (scanf("%d", &vehicles[i]) != 1 ||
            vehicles[i] < 0) {
            printf("Invalid input\n");
            return 1;
        }

        if (vehicles[i] > max) {
            max = vehicles[i];
            priority = i;
        }
    }

    greenTime = max * 2;

    if (greenTime < 10)
        greenTime = 10;

    if (greenTime > 60)
        greenTime = 60;

    printf("Priority Road: %s\n", roads[priority]);
    printf("Green Signal: %d seconds\n", greenTime);

    return 0;
}
```

### OUTPUT 

Enter vehicles for North: 15

Enter vehicles for South: 50

Enter vehicles for East: 20

Enter vehicles for West: 10


Priority Road: South

Green Signal: 60 seconds

### BUG IDENTIFICATION

<img width="1097" height="611" alt="image" src="https://github.com/user-attachments/assets/bfc26cba-1cea-4b27-811b-2496c2eefc55" />

# TESTING

<img width="955" height="375" alt="image" src="https://github.com/user-attachments/assets/ac172135-e899-44aa-9127-b8b7b41b0dc0" />

#  CODE QUALITY ANALYSIS

<img width="985" height="409" alt="image" src="https://github.com/user-attachments/assets/faba170d-c7a2-475f-ae5f-76de1dbc92e2" />


# AI TOOLS COMAPRSION

<img width="1067" height="602" alt="image" src="https://github.com/user-attachments/assets/45624969-93ca-4407-aa69-45040d05e3ff" />


# CONCLUSION

The Persona Pattern was applied to develop a smart traffic light control system based on vehicle density. Python, C and Java implementations were generated for the same engineering problem. The experiment demonstrates the usefulness of AI-assisted programming while highlighting the need for code testing, optimisation and engineering safety validation.


# Result: The corresponding Prompt is executed successfully.
