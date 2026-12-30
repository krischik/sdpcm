############################################################# {{{1 ##########
#  Copyright © 2026 … 2026 Martin Krischik «krischik@users.sourceforge.net»
#############################################################################
#  This program is free software: you can redistribute it and/or modify
#  it under the terms of the GNU General Public License as published by
#  the Free Software Foundation, either version 3 of the License, or
#  (at your option) any later version.
#
#  This program is distributed in the hope that it will be useful,
#  but WITHOUT ANY WARRANTY; without even the implied warranty of
#  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
#  GNU General Public License for more details.
#
#  You should have received a copy of the GNU General Public License
#  along with this program.  If not, see «http://www.gnu.org/licenses/».
############################################################# }}}1 ##########

.PHONY: all development release validation pretty doc clean help

all: development development2

development release validation:
	alr -C sdpcm			build	--$(@)
	alr -C picowi			build	--$(@)
	alr -C enet_bcm43362		build	--$(@)
	alr -C enet_picowi		build	--$(@)
	alr -C examples/blink		build	--$(@)
	alr -C examples/emw3165_ping	build	--$(@)
	alr -C examples/enet_ping	build	--$(@)

development2 release2 validation2:
	alr -C pico2wi			build	--$(@:%2=%)
	alr -C enet_pico2wi		build	--$(@:%2=%)
	alr -C examples/pico2w_blink	build	--$(@:%2=%)
	alr -C examples/pico2w_ping	build	--$(@:%2=%)

update clean:
	-alr index --update-all
	alr -C sdpcm			$(@)
	alr -C picowi			$(@)
	alr -C pico2wi			$(@)
	alr -C enet_bcm43362		$(@)
	alr -C enet_picowi		$(@)
	alr -C enet_pico2wi		$(@)
	alr -C examples/blink		$(@)
	alr -C examples/emw3165_ping	$(@)
	alr -C examples/enet_ping	$(@)
	alr -C examples/pico2w_blink	$(@)
	alr -C examples/pico2w_ping	$(@)

edit_version:
	gvim */alire.toml

edit_make:
	gvim GNUmakefile

############################################################# {{{1 ##########
# vim: set nowrap tabstop=8 shiftwidth=4 softtabstop=8 noexpandtab :
# vim: set textwidth=0 filetype=make foldmethod=marker :
# vim: set spell spelllang=en_gb :
