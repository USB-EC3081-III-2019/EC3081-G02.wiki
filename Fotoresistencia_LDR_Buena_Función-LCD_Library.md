#include <stdio.h>
#include <stdlib.h>
#define _XTAL_FREQ 4000000
#include "LDR.h"

#include <xc.h>
#pragma config FOSC = XT        // Oscillator Selection bits (XT oscillator)
#pragma config WDTE = OFF       // Watchdog Timer Enable bit (WDT disabled)
#pragma config PWRTE = OFF      // Power-up Timer Enable bit (PWRT disabled)
#pragma config CP = OFF         // FLASH Program Memory Code Protection bits (Code protection off)
#pragma config BOREN = OFF      // Brown-out Reset Enable bit (BOR disabled)
#pragma config LVP = OFF        // Low Voltage In-Circuit Serial Programming Enable bit (RB3 is digital I/O, HV on MCLR must be used for programming)
#pragma config CPD = OFF        // Data EE Memory Code Protection (Code Protection off)
#pragma config WRT = ON         // FLASH Program Memory Write Enable (Unprotected program memory may be written to by EECON control)

//Funciones
unsigned int ADC_Read(unsigned char canal);
void PIC_Confi_In();

void main() {
    PIC_Confi_In();

    //Analogico Digital
    ADCON1bits.PCFG = 0x1110; //RA0 será la entrada analógica

        //Perifericos (Iniciar configuraciones analogicas)
    ADCON0bits.ADCS = 0b00; //ADCS1:ADCS0: A/D Conversion Clock Select bits 00 = FOSC/2    
    ADCON0bits.ADON = 1; //Encendemos el modulo analogico
    ADCON1bits.ADFM = 1; //Justificación a la derecha(De esta manera, los bits más significativos se almacenan en ADRESH)


    ////////////////////////////Inicio//////////////////////////////////////////

    LCD_Confi_In();
    LCD_Cmd(0x01);
    __delay_ms(2);

   
    //Bucle
    while (1) {
        int x;
        char n;
        n = ' ';
        int valor;
        long lumenes;
        int uni, dec, cen, mil;
        valor = ADC_Read(0); //Se coloca 0 porque es el canal analogico RA0
        if (valor > 725) {
            lumenes = (-6 * valor + 5010) / 10;
            if (valor > 835)
                lumenes = 0;
        } else {
            lumenes = ((8 * valor / 1000 - 11600 / 1000) * valor) + 4271;   //la ecuación más bonita posible de las obtenidas
    
        }
        x = 1;
        if (x == 0) {
            if (lumenes < 30) {
                PORTCbits.RC6 = 1;
                PORTCbits.RC6 = 0;
            }
        }
        if (x == 1) {
            LCD_Escribir_STR("Los Lumenes Son:");
            LCD_Cursor(-10, 2);
            if (lumenes < 0) {
                lumenes = -lumenes;
            }
            mil = (lumenes) / 1000;
            LCD_Escribir('0' + mil);
            cen = (lumenes - mil * 1000) / 100;
            LCD_Escribir('0' + cen);
            dec = (lumenes - mil * 1000 - cen * 100) / 10; // a partir de aqui es el error
            LCD_Escribir('0' + dec);
            uni = lumenes % 10;
            LCD_Escribir('0' + uni);
            __delay_ms(500);
            LCD_Cmd(0x02);
        }
    }
}

//////////////////////////////Funcion para la Lectura//////////////////////////////////

unsigned int ADC_Read(unsigned char canal) {
    ADCON0 &= 0xC5; //Valor para reiniciar los canales a 0
    ADCON0bits.CHS = canal; //Se elige el canal
    __delay_ms(2); //Espera para el cambio
    GO_nDONE = 1; //Se activa la 
    while (GO_nDONE); //Esperamos hasta que terminen
    int X = ADRESH << 8;
    X = X + ADRESL; //Los valores se guardarán en el registro ADRES H(2 mas significativos) L(6 menos significativos)
    return (X);

}





