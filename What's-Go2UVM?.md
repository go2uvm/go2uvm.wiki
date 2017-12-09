In simple words, _Go2UVM_ is an open-source, SystemVerilog package around Accellera UVM base class library. It provides a test layer around standard UVM to hide the common complexities such as:
	
* Phasing (reset_phase, main_phase etc.)
* Objection mechanism (A must in UVM to get even a simple stimulus through to the DUT)
* Multiple layers of components, that at times, smaller designs may not require
* Hierarchical component hook-ups via UVM’s preferred uvm_component::new (string name, uvm_component parent) pattern
* UVM macros that may not add value to a given task at hand

Go2UVM also provides a set of “apps” on top of UVM & Go2UVM libraries to address targeted problems faced by design teams trying to adopt UVM.
Powered by a strong EDA background, Go2UVM team brings productivity tools developed by CVC (http://www.cvcblr.com) over many years and being brought to the market via our new spin-off VerifWorks (http://www.verifworks.com) 

We at **VerifWorks** are engineers like you – the high-end ASIC/FPGA Design & Verification professionals. Hence, we would love to hear any sincere, straightforward feedback about our tools and strive to continuously improve the quality. 

