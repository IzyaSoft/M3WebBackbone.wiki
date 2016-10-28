1. Main trouble - is the interrupt levels: configMAX_SYSCALL_INTERRUPT_PRIORITY and configLIBRARY_LOWEST_INTERRUPT_PRIORITY must be set properly, these values depends on number of BASPRI priority bits for using CPU (i.e. 4 LPC1768 - 5 bits). These values mismatch lead me to **Schedudelr was not started**.

 '#ifdef __NVIC_PRIO_BITS

 	#define configPRIO_BITS                    __NVIC_PRIO_BITS

 '#else

	#define configPRIO_BITS                    5        /* 32 priority levels */

 '#endif

/* The lowest priority. */

 #define configKERNEL_INTERRUPT_PRIORITY 	   (31 << (8 - configPRIO_BITS))

/* Priority 5, or 160 as only the top three bits are implemented. */

 #define configMAX_SYSCALL_INTERRUPT_PRIORITY      (5 << (8 - configPRIO_BITS))

 #define configLIBRARY_LOWEST_INTERRUPT_PRIORITY configMAX_SYSCALL_INTERRUPT_PRIORITY


2. BufferAllocator I received **bus error** when i used BufferAllocator1.c