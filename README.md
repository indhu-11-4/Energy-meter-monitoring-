#include <stdio.h>

int main() {
    float previousReading, currentReading;
    float units, bill;

    printf("===== ENERGY METER MONITORING SYSTEM =====\n");

    printf("Enter Previous Meter Reading (kWh): ");
    scanf("%f", &previousReading);

    printf("Enter Current Meter Reading (kWh): ");
    scanf("%f", &currentReading);

    if (currentReading < previousReading) {
        printf("\nInvalid meter readings!\n");
        return 0;
    }

    units = currentReading - previousReading;

    // Electricity bill calculation
    if (units <= 100) {
        bill = units * 2.00;
    }
    else if (units <= 200) {
        bill = (100 * 2.00) + ((units - 100) * 3.00);
    }
    else {
        bill = (100 * 2.00) + (100 * 3.00) +
               ((units - 200) * 5.00);
    }

    printf("\n----- ENERGY DETAILS -----\n");
    printf("Energy Consumed : %.2f kWh\n", units);
    printf("Estimated Bill  : Rs. %.2f\n", bill);

    return 0;
}
