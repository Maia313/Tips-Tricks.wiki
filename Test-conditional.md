```js
import React from 'react'
import { shallow } from 'enzyme'
import {
  SettingsContainer,
  mapStateToProps,
  mapDispatchToProps,
} from '../SettingsContainer'
import copy from 'copy-to-clipboard'
import mockdate from 'mockdate'

jest.mock('actions', () => require('../../../../__mocks__/actions'))

jest.mock('copy-to-clipboard', () =>
  jest.fn(value => {
    return value.indexOf('badSim') === -1
  })
)

describe('routes/SettingsContainer', () => {
  let addNotification
  let changeCallForwarding
  let changeCostControl
  let changeVoicemail
  let costControlStatus
  let component
  let getSettings
  let instance
  let openModal
  let pause
  let simcard
  let terminate
  let setSettingsError

  beforeEach(() => {
    addNotification = jest.fn()
    changeCallForwarding = jest.fn()
    changeCostControl = jest.fn()
    changeVoicemail = jest.fn()
    costControlStatus = jest.fn()
    getSettings = jest.fn()
    openModal = jest.fn()
    simcard = jest.fn()
    pause = jest.fn()
    terminate = jest.fn()
    setSettingsError = jest.fn()

    mockdate.set('2017-08-11 15:00')

    component = shallow(
      <SettingsContainer
        addNotification={addNotification}
        changeCallForwarding={changeCallForwarding}
        changeCostControl={changeCostControl}
        changeVoicemail={changeVoicemail}
        costcontrol
        costControlStatus={costControlStatus}
        getSettings={getSettings}
        openModal={openModal}
        pause={pause}
        sim={{}}
        simcard={simcard}
        terminate={terminate}
        setSettingsError={setSettingsError}
      />
    )

    instance = component.instance()
  })

  afterEach(() => {
    mockdate.reset()
  })

  it('renders Settings', () => {
    expect(component).toMatchSnapshot()
  })

  it('gets cost control and sim card information on componentDidMount', () => {
    expect(costControlStatus).toHaveBeenCalled()
    expect(simcard).toHaveBeenCalled()
  })

  describe('#copySimcardNumber', () => {
    it('copies simcard number', () => {
      component.setProps({
        sim: {
          icc: '1234',
        },
      })

      instance.copySimcardNumber()

      expect(copy).toHaveBeenCalledWith('1234')
    })

    it('adds a notification on successful copy', () => {
      component.setProps({
        sim: {
          icc: '1234',
        },
      })

      instance.copySimcardNumber()

      expect(addNotification).toHaveBeenCalledWith({
        message: 'Simkortsnummer kopierat',
        timeout: 5000,
        type: 'success',
      })
    })

    it('does not add a notification if copy fails', () => {
      component.setProps({
        sim: {
          icc: 'badSim',
        },
      })

      instance.copySimcardNumber()

      expect(addNotification).not.toHaveBeenCalled()
    })
  })

  describe('#copySimcardPuk', () => {
    it('copies simcard number', () => {
      component.setProps({
        sim: {
          puk1: '4321',
        },
      })

      instance.copySimcardPuk()

      expect(copy).toHaveBeenCalledWith('4321')
    })

    it('adds a notification on successful copy', () => {
      component.setProps({
        sim: {
          puk1: '4321',
        },
      })

      instance.copySimcardPuk()

      expect(addNotification).toHaveBeenCalledWith({
        message: 'PUK-kod kopierad',
        timeout: 5000,
        type: 'success',
      })
    })

    it('does not add a notification if copy fails', () => {
      component.setProps({
        sim: {
          puk1: 'badSim',
        },
      })

      instance.copySimcardPuk()

      expect(addNotification).not.toHaveBeenCalled()
    })
  })

  describe('#handlePause', () => {
    it('calls pause with 1st of next month as date', () => {
      instance.handlePause()

      expect(pause).toHaveBeenCalledWith('1 september')
    })
  })

  describe('#handleTerminate', () => {
    it('calls terminate with validationNumber', () => {
      component.setState({
        validationPhoneNumber: '0701234567',
      })

      instance.handleTerminate()

      expect(terminate).toHaveBeenCalledWith('0701234567', '1 september')
    })
  })

  describe('#updateValidationPhoneNumber', () => {
    it('updates validation number', () => {
      instance.updateValidationPhoneNumber({
        target: {
          value: '07012',
        },
      })

      expect(component.state().validationPhoneNumber).toEqual('07012')
    })
  })

  describe('#handleCostControl', () => {
    it('updates validation number', () => {
      instance.handleCostControl()

      expect(changeCostControl).toHaveBeenCalledWith(true)
    })
  })

  describe('#handleChangeVoicemail', () => {
    it('updates voicemail', () => {
      component.setProps({
        hasVoicemail: true,
      })

      instance.handleChangeVoicemail()

      expect(changeVoicemail).toHaveBeenCalledWith(true)
    })
  })

  describe('#mapStateToProps', () => {
    it('sets correct state', () => {
      expect(mapStateToProps({})).toMatchSnapshot()
    })
  })

  describe('#mapDispatchToProps', () => {
    it('sets actions as props', () => {
      expect(mapDispatchToProps).toMatchSnapshot()
    })
  })
})

```