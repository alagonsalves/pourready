# PourReady - Project Specification

## Team Members
- Alaka'i
- Jaykob
- Omni

## Purpose

PourReady is a concrete takeoff, estimating, and pour
planning application designed to help construction
professionals accurately calculate material quantities,
estimate costs, and coordinate concrete pours.

The application will reduce manual calculations,
material waste, and concrete ordering errors by
combining multiple planning tools into one application.

## Users

- Concrete contractors
- Construction estimators
- Superintendents
- Project managers
- Construction management students

Users are expected to understand basic construction
terminology, dimensions, and concrete construction
methods. No programming experience is required.

## Inputs

### Project Structure
- Project
- Pour phases
- Concrete elements

Each pour phase belongs to one project and may contain
multiple concrete elements. Each concrete element belongs
to one pour phase.

### Project Information
- Project name
- Project location
- Pour phase name
- Pour date

### Concrete Elements
- Element name
- Element type
- Quantity of identical elements
- Length
- Width
- Height or thickness
- Diameter, when applicable

Supported element types:
- Slabs
- Continuous footings
- Isolated pad footings
- Foundation walls
- Circular piers

### Concrete Ordering
- Waste allowance percentage
- Truck capacity in cubic yards
- Supplier ordering increment
- Concrete price per cubic yard

### Material Takeoff
- Rebar size
- Rebar spacing
- Concrete cover
- Required lap length
- Rebar stock length
- Formwork dimensions
- Material unit prices

### Pour Planning
- Concrete placement rate
- Truck arrival interval
- Crew size
- Hourly labor rate
- Equipment rental costs
- Fixed delivery fees
- Short-load fee
- Short-load threshold in cubic yards

### Delivery Tracking
- Truck number
- Delivered concrete quantity
- Arrival time
- Delivery status

## Calculations

All calculations will use US customary units. Length,
width, height, and thickness may be entered as feet plus
decimal inches or converted to decimal feet. Concrete
quantities will be stored and calculated in cubic yards.
For calculation purposes, dimensions entered in feet and
decimal inches will be converted to decimal feet:

Decimal feet = Feet + (Inches / 12)

The application must maintain full calculation precision
until a value is displayed or applied to a supplier
ordering increment. Displayed values may be rounded for
readability. Results used in later calculations must not
be rounded first.

Positive dimensions, truck capacities, ordering increments,
and meaningful placement rates are required where those
values apply. Element quantities, waste percentages,
and prices may be zero. Negative values are invalid.
An element quantity of zero contributes no concrete
volume and requires no trucks.

### Concrete Volume

Rectangular slabs:
Volume (ft3) = Length x Width x Thickness

Rectangular continuous or pad footings:
Volume (ft3) = Length x Width x Height

Foundation walls:
Volume (ft3) = Length x Height x Thickness

Circular piers:
Volume (ft3) = pi x (Diameter / 2)^2 x Height

Volume (yd3) = Volume (ft3) / 27

Element total = Volume x Quantity

Phase volume = Sum of element volumes within the phase

### Waste Allowance

Adjusted volume = Phase volume x (1 + Waste % / 100)

Recommended order quantity will be rounded upward
to the supplier's specified ordering increment.

Each pour phase will be calculated independently:
Supplier-rounded order quantity =
CEILING(Adjusted phase volume / Ordering increment)
x Ordering increment

A zero or negative phase volume will produce a zero
recommended order quantity. Waste allowance may be zero.
The ordering increment and truck capacity must be positive.

### Truckload Planning

Number of trucks =
Round up (Order quantity / Truck capacity)

Final truck quantity =
Order quantity - (Number of trucks - 1) x Truck capacity

If the order quantity is zero, no trucks are required.

### Rebar Takeoff

Rebar quantities will be calculated using simplified
takeoff rules based on user-specified bar size, spacing,
concrete cover, lap length, stock length, reinforcement
layout, and unit prices.

The application will calculate:
- Number of bars
- Total linear footage
- Estimated stock quantities
- Total rebar weight
- Estimated material cost

The application will not determine structural
reinforcement requirements.

### Formwork Takeoff

For each concrete element, the user will select the
faces that require forming. The application will calculate
the area of each selected face from the element dimensions.

Formwork panel requirements will use the selected panel
length and width. The adjusted panel quantity is:

Required panel quantity =
CEILING((Selected face area / Net panel area)
x (1 + Waste % / 100))

Panel waste, material unit prices, studs, fasteners,
and other formwork accessories may be included only
when the corresponding user inputs are available.
The application will not engineer formwork or shoring
systems.

### Pour Duration

Estimated placement duration =
Concrete order quantity / Effective placement rate

Truck delivery intervals and unloading rates will
also be considered when estimating pour duration.

### Cost Estimating

Concrete cost = Order quantity x Concrete unit price

Labor cost =
Number of workers x Hours x Hourly labor rate

A fixed delivery fee may be charged for the pour phase.
For each planned or recorded truck with a quantity less
than the configurable short-load threshold, one short-load
fee is added. A truck quantity equal to the threshold is
not considered short. The threshold is a per-truck
quantity in cubic yards.

Total estimated cost =
Concrete cost + Rebar cost + Formwork cost
+ Labor cost + Equipment cost + Fixed delivery fees
+ Short-load fees

### Delivery Tracking

Total delivered = Sum of recorded delivery quantities

Remaining scheduled quantity =
Maximum of zero or Order quantity - Total delivered

Delivery progress =
Total delivered / Order quantity x 100

For an order quantity greater than zero, progress shown
to the user is capped at 100 percent. If total delivered
exceeds the ordered quantity, the application will keep
the exact delivered total and display an over-delivery
warning. For a zero order quantity, no progress percentage
is calculated and progress is displayed as 0 percent.

Delivered quantity is not necessarily the same as
placed concrete quantity.

## Outputs

- Individual concrete element quantities
- Total concrete volume by pour phase
- Total project concrete volume
- Recommended concrete order quantities
- Number of required concrete trucks
- Final truck quantity
- Rebar material quantities
- Formwork material quantities
- Estimated pour duration
- Itemized cost estimates
- Delivery progress
- Visual concrete element diagrams
- Printable project summary

## Screens

### 1. Project Dashboard
Displays the project name, total concrete quantity,
estimated cost, and individual pour phases.

Users can create, open, save, and manage projects.

### 2. Concrete Takeoff
Users can add, edit, and remove concrete elements.

Each element includes a diagram showing the required
dimensions and calculated concrete volume.

### 3. Material Takeoff
Users enter reinforcement and formwork requirements
to calculate estimated material quantities and costs.

### 4. Pour Planner
Displays pour phases, waste allowances, recommended
order quantities, truckloads, and estimated durations.

### 5. Cost Estimate
Displays an itemized breakdown of material, labor,
equipment, and delivery costs.

### 6. Delivery Tracker
Users manually record concrete truck deliveries and
monitor delivered and remaining order quantities.

### 7. Project Report
Displays a printable summary of the project quantities,
costs, and pour plan.

## Platform and Structure

PourReady will be a mobile-friendly web application.
Layouts will use responsive forms, tables, and cards
so project information remains usable on narrow screens.
Units and calculated versus entered values will be clearly
labeled. Invalid values will produce field-level validation
messages where practical.

The application will use:
- HTML
- CSS
- JavaScript
- Browser local storage
- GitHub Pages

Calculation logic will be separated from interface code
where practical so volume, ordering, truck, rebar,
formwork, cost, and delivery calculations can be tested
independently. Browser local storage will be used to save
and load projects, phases, elements, and delivery records.

The application will run without a backend server
or paid external services.

Project files:
- index.html: Application code, styling, and interface
- spec.md: Project requirements and validation plan
- AGENTS.md: Team and AI development rules
- prompts.md: Team AI prompt history
- README.md: Project overview and usage instructions

## Out of Scope

- Structural engineering design
- Determining required reinforcement
- Engineering formwork or shoring systems
- Automated construction safety approval
- GPS tracking of concrete trucks
- Automatic ordering from concrete suppliers
- Real-time supplier pricing
- User accounts and cloud databases
- Automatic quantity extraction from construction plans

## Development Priorities

### First Working Version
- Project creation
- Concrete element calculations
- Multiple concrete elements
- Separate pour phases
- Waste allowance
- Truckload planning
- Concrete cost calculations
- Save and load projects
- Printable project reports

### Additional Features
- Visual diagrams
- Rebar takeoff
- Formwork takeoff
- Pour duration estimating
- Manual delivery tracking

## Team Workflow

### Alaka'i
- Repository management
- Concrete volume calculations
- Visual diagrams
- Rebar and formwork takeoffs

### Jaykob
- Pour phase management
- Concrete ordering calculations
- Truckload planning
- Pour duration estimating

### Omni
- Cost estimating
- Delivery tracking
- Save and load functionality
- Printable project reports

### Shared Responsibilities
- Application design
- AI design review
- Independent calculation verification
- Application testing
- Documentation

Each team member will use their own GitHub account,
enter their own AI prompts, and make their own commits.

Team members will pull the latest changes before
starting work and push validated changes regularly.

## Design Review

The initial design review identified the following concerns:

- The project hierarchy and relationships between projects,
  phases, and elements were not formally specified.
- Waste and ordering increments could be applied globally
  or inconsistently instead of independently by phase.
- Dimension units and calculation precision could lead to
  inconsistent or premature rounding.
- Rebar and formwork requirements could exceed the time
  available for a one-week first working version.
- Delivery overages, short-load fees, and pour-duration
  formulas needed more explicit definitions.
- Local storage, deletion behavior, responsive layouts,
  print output, and validation edge cases needed to be
  addressed in the requirements.
- The original review sample was a 10 ft x 10 ft slab;
  the slab thickness must also be stated to calculate volume.
  The corrected 10 ft x 10 ft x 4 in example below uses
  decimal-inch to decimal-foot conversion.

The following proposed decisions are now included for team
review. They have not yet been approved by every team member.

1. Use a project → pour phase → concrete element hierarchy.
   This is simple, directly supports multiple phases, and
   keeps element calculations isolated by phase.

2. Apply waste allowances and supplier ordering increments
   independently to each pour phase. Independent rounding
   prevents small phases from being hidden in one large
   project total and matches the supplier order pattern.

3. Use feet and decimal inches for entered dimensions and
   cubic yards for concrete quantities. This matches US
   customary construction units and avoids mixed conversion
   units throughout the calculations.

4. Maintain full calculation precision until display or
   supplier ordering. This avoids cumulative rounding errors
   and follows the AGENTS.md calculation requirements.

5. Require positive dimensions, truck capacities, and
   ordering increments. Allow zero element quantities,
   prices, and waste allowances. This permits zero-volume
   and no-cost test cases while rejecting quantities that
   cannot participate meaningfully in a calculation.

6. Use simplified rebar takeoffs based on user-specified
   reinforcement requirements. The application will report
   quantities but will not determine structural reinforcement.

7. Calculate formwork quantities using user-selected formed
   faces, panel dimensions, and waste allowances. This keeps
   formwork estimates configurable without engineering or
   shoring-system logic.

8. Allow delivered quantities to exceed the ordered quantity,
   warn the user, and cap displayed progress at 100 percent.
   This preserves the exact delivery total while avoiding
   an invalid or misleading progress value above 100 percent.

9. Use browser local storage for project saving and loading.
   This meets the no-backend and no-paid-service constraints,
   with the understanding that browser storage is not a
   cross-device or permanent backup.

10. Include mobile-friendly layouts, clearly labeled units,
    input validation, deletion confirmations, and printable
    reports. These items reduce field-use and data-loss risks.

11. Prioritize concrete volume, pour phases, waste, truck
    planning, concrete costs, save/load, and reporting for the
    first working version. Rebar, formwork, advanced pour
    duration, diagrams, and delivery tracking remain stretch
    goals unless implementation capacity becomes available.

12. Separate calculation logic from interface code where
    practical. This improves testing and prevents UI changes
    from altering calculation behavior.

13. Use a configurable per-truck short-load threshold. Apply
    one short-load fee when a planned or recorded truck
    quantity is below the threshold. A fixed delivery fee is
    added separately for the pour. This makes supplier and
    delivery charges explicit and avoids ambiguity.

## Validation Plan

Validation cases will be calculated independently before
their expected values are encoded in tests. Tests must not
change expected results to match an implementation defect.
All test values should retain full precision during
calculation and round only for display.

### Concrete volume cases

1. A 10 ft x 10 ft slab with a 4 in thickness, quantity 1:
   gross volume = 14.814814 cubic yards.
   With 10 percent waste, adjusted volume =
   16.296296 cubic yards.
   With a 0.25 cubic-yard supplier increment, recommended
   order quantity = 16.50 cubic yards.

2. A circular pier with 5 ft diameter and 8 ft height,
   quantity 4:
   volume per pier = 5.817762 cubic yards, and total
   project volume = 23.271048 cubic yards.

3. A foundation wall 40 ft long by 8 ft high by 0.5 ft
   thick:
   gross volume = 5.925926 cubic yards.

4. A 10 ft x 10 ft slab with a 4 in thickness, quantity 0:
   gross and adjusted volume = 0 cubic yards and no trucks.

### Ordering and truck cases

1. 16.5 cubic-yard order with 10 cubic-yard truck capacity:
   2 trucks; full truck quantity = 10 cubic yards and final
   truck quantity = 6.5 cubic yards.

2. 20 cubic-yard order with 10 cubic-yard truck capacity:
   2 trucks; full and final truck quantities = 10 cubic yards.

3. 7 cubic-yard order with 10 cubic-yard truck capacity:
   1 truck; final truck quantity = 7 cubic yards.

4. Zero-cubic-yard order with positive truck capacity:
   0 trucks.

### Waste and phase cases

1. One 10 cubic-yard phase and one 4 cubic-yard phase,
   each with 10 percent waste and a 1 cubic-yard increment:
   first order = 11 cubic yards and second order =
   5 cubic yards.

2. The same two phases may be compared with combined waste
   and rounding to verify that independent phase rounding
   does not accidentally round the combined project volume.

### Cost and fee cases

1. 16.5 cubic-yard order at $150 per cubic yard:
   concrete cost = $2,475.

2. 16.5 cubic-yard order split into 10 cubic-yard and
   6.5 cubic-yard trucks with a 8 cubic-yard threshold:
   one short-load fee is applied only to the 6.5 cubic-yard
   truck. A fixed delivery fee is added once per pour.

3. Crew of 4 for 6 hours at $35 per hour:
   labor cost = $840.

### Delivery cases

1. 10 cubic-yard order with 6 cubic yards delivered:
   progress = 60 percent and remaining = 4 cubic yards.

2. 10 cubic-yard order with 12 cubic yards delivered:
   progress display = 100 percent, remaining = 0 cubic
   yards, and an over-delivery warning is shown.

3. Zero-cubic-yard order: progress = 0 percent with no
   division by zero and no progress warning unless a
   delivery quantity was recorded.

### Input and storage cases

1. Negative dimensions, negative truck capacity, zero truck
   capacity, negative waste, negative prices, and zero or
   negative ordering increments must be rejected.

2. Element quantity may be zero and must contribute no
   concrete volume.

3. Saving and reloading a project containing decimal
   dimensions, phases, elements, and delivery records must
   preserve values within the application's defined precision.

4. Invalid or corrupted browser local-storage data must
   produce a recoverable error and must not overwrite valid
   saved data automatically.
