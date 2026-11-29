#
# Makefile for the Novatek NT36xxx touchscreen driver.
#
# Each configuration option enables a list of files.

obj-$(CONFIG_TOUCHSCREEN_NT36672C_SPI) += nvt_36672c.o
nvt_36672c-y := nt36xxx.o nt36xxx_fw_update.o nt36xxx_ext_proc.o nt36xxx_mp_ctrlram.o

obj-$(CONFIG_TOUCHPANEL_NOVATEK) += nt36xxx_spi.o
nt36xxx_spi-y := nt36xxx.o nt36xxx_fw_update.o nt36xxx_ext_proc.o nt36xxx_mp_ctrlram.o spring-novatek.o spring-novatek-touch.o

ccflags-y += -Wno-macro-redefined
