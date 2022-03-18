The components are wired on a top-level file. The block diagram is the following.
![Block diagram](https://github.com/OshkarVTec/Reto_Diseno_Logica_Programable/blob/main/SmartSelect_20220318-085334_Samsung%20Notes.jpg)
The resulting Schematic in Vivado corresponds to the previous diagram.
![Schematic](https://github.com/OshkarVTec/Reto_Diseno_Logica_Programable/blob/main/Esquematico.jpg)
The top-level file includes all the components first, and then connects them using temporal signals and its input and output ports.
There is a multiplexor signal that selects the input depending on the required port.

```vhd
signal  in_tmp     : std_logic_vector(7 downto 0) := "00000000";
signal  port_sel   : std_logic_vector(7 downto 0) := "00000000";
signal  write_tmp  : std_logic := '0';
signal  output_spi    : std_logic_vector(7 downto 0) := "00000000";
signal  output_uart   : std_logic_vector(7 downto 0) := "00000000";
signal  out_tmp  : std_logic_vector(7 downto 0) := "00000000";
signal  mux_tmp    : std_logic_vector(7 downto 0) := "00000000";



									  
begin
    picoblaze: embedded_kcpsm6 port map(in_port => in_tmp, out_port => out_tmp, port_id => port_sel, write_strobe => write_tmp, clk => clock, rst => reset);
    mux_tmp <= output_spi when (port_sel(6) = '1') else
                output_uart when (port_sel(4) = '1') else
                (others => '0');
	uart : modulo_uart port map(CLK => clock, RST => reset, PORT_ID => port_sel, INPUT_PORT => out_tmp,OUTPUT_PORT => output_uart, WRITE_STROBE => write_tmp, TX => tx, RX => rx);
    spi : modulo_spi port map(CLK => clock, RST => reset, PORT_ID => port_sel, OUTPUT_PORT => output_spi, MISO => MISO, SCLK => SCLK, SS_N => SS_N, MOSI => MOSI);
	disp : puerto_7segmentos port map(CLK => clock, RST => reset, PORT_ID => port_sel, INPUT_PORT => out_tmp, WRITE_STROBE => write_tmp, SEGMENTOS => display, CONTROL => control);
	salida_leds : puerto_salida_leds port map (CLK => clock, RST => reset, SALIDA => leds, WRITE_STROBE => write_tmp, PORT_ID => port_sel, INPUT_PORT => out_tmp);
	registro: registro_puerto_entrada port map (CLK => clock, RST => reset, D => mux_tmp, Q => in_tmp);
    
end Behavioral;
```