 Altium lib directory structure

 ROOT
 - Lib_Altium_General.xls
 - Lib_General.DbLib

 > DEV // Development space
   > FootPrints // footprints
   > Symbols    // Symbols
   > Models     // STEP Models
   > Scripts    // PAS Scripts

 > DOCs
   - Help_Oficial.txt   // Links to Helps
   - Hot_Key.txt        // HotKeys
   - Lessons_Video.txt  // Video Lessons
   - Rules.md           // RULES for lib creation
   - Struct.md          // This file

 > FootPrints
   - caps_disk.PcbLib
   -caps_electrolytic.PcbLib
   -caps_film.PcbLib
   -caps_smd.PcbLib

   - Conn_PLS_PLD.PcbLib
   - Conn_terminal_screw.PcbLib
   - Conn_terminal_spring.PcbLib

   - discrette_active.PcbLib

   - IC.PcbLib

   - inducts_smd.PcbLib
   - inducts_TH.PcbLib

   - Misc.PcbLib

   - res_smd.PcbLib
   - res_th.PcbLib
   - res_var.PcbLib

 > Models // STEP Models

 > Symbols // schematic symbols
   - Conn.SchLib // connectors
   - Discrettes.SchLib // discrette components
        // resistors
        // capacitors
        // diodes (+bridges, leds, tvs, zenner etc.)
        // transistors
        // inductors
   - IC_Logic.SchLib //
   - IC_Power.SchLib //
   - IC_Proc.SchLib  //
   - IC_RF.SchLib    //
   - Misc.SchLib     //
        // crystal resonator
        // crystal oscillator

 > TestProj // Pcb Altium project for components testing

 > Tmp      // Temporary files

 
