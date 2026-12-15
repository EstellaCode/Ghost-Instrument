/*
 ____  _____ _        _
| __ )| ____| |      / \
|  _ \|  _| | |     / _ \
| |_) | |___| |___ / ___ \
|____/|_____|_____/_/   \_\
http://bela.io
*/

#include <Bela.h>
#include <libraries/Trill/Trill.h>
#include <libraries/Biquad/Biquad.h>
#include <vector>
#include <cstring>
#include <cmath>
#include <libraries/AudioFile/AudioFile.h>
#include <libraries/Scope/Scope.h> // allows me to see grains and windows on the scope whilst building granulator

Scope scope; // scope object for visualizing grains and windows

#define NUM_CAP_CHANNELS 30

// number of copper stars
const int numStars = 7;

// number of copper pads per star
const int numPadsPerStar = 4;

// each pad's maximum reading in playing position, in enum order: bright, down, dark, up
const float padMax[numStars][numPadsPerStar] = {
    {0.17, 0.28, 0.26, 0.29}, // 0 Merope
    {0.32, 0.34, 0.30, 0.32}, // 1 Electra
    {0.28, 0.24, 0.28, 0.32}, // 2 Celeano
    {0.30, 0.28, 0.36, 0.32}, // 3 Taygete
    {0.21, 0.16, 0.19, 0.20}, // 4 Maia
    {0.35, 0.31, 0.31, 0.33}, // 5 Asterope
    {0.28, 0.20, 0.24, 0.15}  // 6 Alcyone
};

//a silent reading of the trill pad.
const float silentReading = 0.1;

// constant for running audio levels from 0-1 instead of 0-4, the biggest total a star reaches; measure on the Bela.
const float maxStarVolume = 2.0;

// headroom constant
const float mixHeadroom = 3.0;

// how long the release fade lasts, in seconds
const float releaseTime = 0.5;

// how much the envelope shrinks every frame after release (worked out in setup)
float gReleaseCoeff;

// store 7 attack audio files for the 7 copper star sounds
const std::string attackAudioFiles[numStars] = {"audio/G_Merope_Attack.wav", "audio/Ab_Electra_Attack.wav", "audio/Bb_Celeano_Attack.wav", "audio/C_Taygete_Attack.wav", "audio/D_Maia_Attack.wav", "audio/Eb_Asterope_Attack.wav", "audio/F_Alcyone_Attack.wav"};

// store 7 loop audio files for the 7 copper star sounds
const std::string loopAudioFiles[numStars] = {"audio/G_Merope_Loop.wav", "audio/Ab_Electra_Loop.wav", "audio/Bb_Celeano_Loop.wav", "audio/C_Taygete_Loop.wav", "audio/D_Maia_Loop.wav", "audio/Eb_Asterope_Loop.wav", "audio/F_Alcyone_Loop.wav"};

// store 7 inharmonic loop textures for the 7 copper star sounds
const std::string loopTextureFiles[numStars] = {"audio/G_Merope_Texture.wav", "audio/Ab_Electra_Texture.wav", "audio/Bb_Celeano_Texture.wav", "audio/C_Taygete_Texture.wav", "audio/D_Maia_Texture.wav", "audio/Eb_Asterope_Texture.wav", "audio/F_Alcyone_Texture.wav"};

// constant for the cutoff of the smoothing filter, this is used to smooth out the readings for volume, up/down balance, and bright/dark balance.
const float filterCutoff = 10;

// pitch bend constant, maximum pitch bend in semitones up or down by 1 semitone,
const float maxPitchBendSemitones = 1;

// length constant for the granulator buffer
const float granBufferSeconds = 4; // 4 second buffer at 44.1kHz

// constant for longest grain in the granulator, in seconds
const float maxGrainSeconds = 0.1;

// constant for the shortest grain in seconds
const float minGrainSeconds = 0.025;

// constant for the LDR covered reading
const float LDRCoveredReading = 0.02;

// constant for the envelope decay time of the granulator grains
const float piezoEnvelopeDecayTime = 0.3; // in seconds

//  the piezo tap threshold measured and tested
const float piezoTapThreshold = 0.02;

// constant the grain gain while frozen
const float frozenGrainGain = 0.5; // starting here so stars plus grains dont clip

// scatter decay time
const float scatterDecayTime = 0.8; // in seconds

// shortest scatter grain in seconds
const float minScatterGrainSeconds = 0.005; // in seconds

// the scatter gain
const float scatterGain = 0.75; //

// constant for the cutoff high pass filter at 70 Hz stereo 
const float highPassCutoffL = 70.0; // in Hz
const float highPassCutoffR = 70.0; // in Hz

// Dead zone for the balance of pads, balance values too close to zero are considered to be zero
const float balanceDeadZone = 0.3;
// function that takes balance value and gives back a cleaned-up balance value, where small wobbles around the centre are ignored.
float cleanBalance(float balanceValue)
{
    if (balanceValue > balanceDeadZone)
    {
        return (balanceValue - balanceDeadZone) / (1.0f - balanceDeadZone);
    }
    else if (balanceValue < -balanceDeadZone)
    {
        return (balanceValue + balanceDeadZone) / (1.0f - balanceDeadZone);
    }
    else
    {
        return 0;
    }
}
// read a sound between two frames, so the playhead can sit between them
float readInterpolated(const std::vector<float> &file, float position)
{
    int index = (int)position;         // the frame just before the playhead
    float fraction = position - index; // how far towards the next frame, 0 to 1
    int nextIndex = index + 1;         // working out the next number of frame I'm on
    if (nextIndex >= (int)file.size()) // checks that the next number actually exists
    {
        nextIndex = 0;
    }
    return file[index] + fraction * (file[nextIndex] - file[index]); // straight line between the two frames
}

// names of the star quarters
enum StarQuarters
{
    brightness,
    pitchBendDown,
    darkness,
    pitchBendUp
};

// A function that gives back a Trill channel number when i give it a star number (0-6) and position
int getTrillChannelNumber(int starNumber, StarQuarters position)
{
    return starNumber * numPadsPerStar + position;
}

// everything about copper stars for a single star is stored in this struct
struct CopperStar
{
    int starNumber;
    float pitchBendDownReading;
    float brightnessReading;
    float pitchBendUpReading;
    float darknessReading;
    float starVolume;
    float upDownBalance;
    float brightDarkBalance;
    bool starIsActive;
    // 3 new struct members for the smoothed values of volume, up/down balance, and bright/dark balance
    float smoothedStarVolume;
    float smoothedUpDownBalance;
    float smoothedBrightDarkBalance;
    // playback
    // which frame of the sound this star is on, for pitch bend interpolation, this is a float instead of an int, so that it can be fractional and interpolate between frames
    float playhead;
    // playhead for the texture sound, which is a separate sound from the attack and loop sounds float instead of an int, so that it can be fractional and interpolate between frames
    float texturePlayhead;
    bool inLoop; // false = playing the attack, true = playing the loop
    bool wasActive;
    float envelope; // the star's current volume, including the release fade      // was the star touched on the previous frame?
    // remember the last outward value
    float heldOutward;
    float heldUpDownBalance;     // remember the last up/down balance value
    float heldBrightDarkBalance; // remember the last bright/dark balance value
};

// Making the stars from the struct blueprint
CopperStar copperStars[numStars];

// Trill object declaration
Trill touchSensor;

// Storage of 14 audio files, 7 attack and 7 loop, and 7 textures for the 7 copper stars
std::vector<std::vector<float>> gAttackSounds[numStars];
std::vector<std::vector<float>> gLoopSounds[numStars];
std::vector<std::vector<float>> gLoopTextures[numStars];

// three new filter lists, one for volume, one for up/down balance, and one for bright/dark balance.
std::vector<Biquad> gVolumeFilters;
std::vector<Biquad> gUpDownBalanceFilters;
std::vector<Biquad> gBrightDarkBalanceFilters;

// new biquad for LDR smoothing
Biquad gLDRFilter;

// global biquad for the high pass filter stereo
Biquad gHighPassFilterL;
Biquad gHighPassFilterR;

// Readings for all the different pads on the Trill Craft
float gSensorReading[NUM_CAP_CHANNELS] = {0.0};

// global variable audioframes per analogue frames
int gAudioFramesPerAnalogFrame = 0;

// global variable for the light sensor readings
float gLDRReading = 0.0;

// Sleep time between reads from the device
unsigned int gTaskSleepTime = 12000; // microseconds

// global for LDR open reading
float gLDROpenReading = 0.0;

// counter for the number of times the LDR reading has been updated
unsigned int gLDRUpdateCount = 0;

// global for LDR light values
float gLDRLightReading = 0.0;

// global for smoothed light values
float gLDRSmoothedReading = 0.0;

// Granulator buffer for storing audio grains
std::vector<float> gGranBuffer;

// implementation of the granulator write pointer
unsigned int gWritePointer = 0;

// global for start position of granulator grain,
unsigned int gGrainStartPosition = 0;

// global for starting length of the very first grain.
unsigned int gGrainLength = 4410; // 0.1 s at 44.1 kHz

// global for counter for how far through the current grain
unsigned int gGrainCounter = 0;

// global for envelope value of the current grain
float gPiezoEnvelope = 0.0;

// global that hold the envelope coefficient for the piezo
float gPiezoEnvelopeCoefficient = 0.0;

// global for the peak value of the piezo envelope
float gPiezoPeak = 0.0;

// global for piezo being above the tap threshold
bool gPiezoWasAboveThreshold = false;

// counting the taps
unsigned int gTapCount = 0;

// bool for if ghost is frozen
bool gGhostFrozen = false;

// float for held light starting at 0
float gHeldLight = 0.0;

// global for scatter amount
float gScatterAmount = 0.0;

// global for the scatter coefficient
float gScatterCoefficient = 0.0;

void loop(void *)
{
    while (!Bela_stopRequested())
    {
        // Read raw data from sensor
        touchSensor.readI2C();
        for (unsigned int i = 0; i < NUM_CAP_CHANNELS; i++)
            gSensorReading[i] = touchSensor.rawData[i];

        // each star instead of each channel is checked for activity, and the readings are stored in the copperStars struct
        for (int i = 0; i < numStars; i++)
        {
            copperStars[i].starNumber = i;
            copperStars[i].pitchBendDownReading = gSensorReading[getTrillChannelNumber(i, pitchBendDown)];
            copperStars[i].brightnessReading = gSensorReading[getTrillChannelNumber(i, brightness)];
            copperStars[i].pitchBendUpReading = gSensorReading[getTrillChannelNumber(i, pitchBendUp)];
            copperStars[i].darknessReading = gSensorReading[getTrillChannelNumber(i, darkness)];
            // use padMax so that everything is using calibrated values, and not raw readings, kept between 0 and 1.
            copperStars[i].brightnessReading /= padMax[i][brightness];
            copperStars[i].brightnessReading = fmaxf(copperStars[i].brightnessReading, 0.0f);
            copperStars[i].brightnessReading = fminf(copperStars[i].brightnessReading, 1.0f);
            copperStars[i].pitchBendDownReading /= padMax[i][pitchBendDown];
            copperStars[i].pitchBendDownReading = fmaxf(copperStars[i].pitchBendDownReading, 0.0f);
            copperStars[i].pitchBendDownReading = fminf(copperStars[i].pitchBendDownReading, 1.0f);
            copperStars[i].darknessReading /= padMax[i][darkness];
            copperStars[i].darknessReading = fmaxf(copperStars[i].darknessReading, 0.0f);
            copperStars[i].darknessReading = fminf(copperStars[i].darknessReading, 1.0f);
            copperStars[i].pitchBendUpReading /= padMax[i][pitchBendUp];
            copperStars[i].pitchBendUpReading = fmaxf(copperStars[i].pitchBendUpReading, 0.0f);
            copperStars[i].pitchBendUpReading = fminf(copperStars[i].pitchBendUpReading, 1.0f);

            // the star is considered active if any of its pads are touched
            copperStars[i].starIsActive = (copperStars[i].pitchBendDownReading > silentReading || copperStars[i].brightnessReading > silentReading || copperStars[i].pitchBendUpReading > silentReading || copperStars[i].darknessReading > silentReading);
            // total of the four stars readings, more skin = louder
            copperStars[i].starVolume = (copperStars[i].pitchBendDownReading + copperStars[i].brightnessReading + copperStars[i].pitchBendUpReading + copperStars[i].darknessReading);

            // scaling line, scale the volume to 0-1
            copperStars[i].starVolume = copperStars[i].starVolume / maxStarVolume;
            // make sure it doesn't go above 1.0.
            copperStars[i].starVolume = fminf(copperStars[i].starVolume, 1.0f);
            // stop volume below 0
            copperStars[i].starVolume = fmaxf(copperStars[i].starVolume, 0.0f);
            // silent star has volume of 0
            if (!copperStars[i].starIsActive)
            {
                copperStars[i].starVolume = 0.0f;
            }

            // balance of the pitch bend up/down
            if (copperStars[i].pitchBendUpReading + copperStars[i].pitchBendDownReading > silentReading)
            {
                copperStars[i].upDownBalance = (copperStars[i].pitchBendUpReading - copperStars[i].pitchBendDownReading) / (copperStars[i].pitchBendUpReading + copperStars[i].pitchBendDownReading);
            }
            else
            {
                copperStars[i].upDownBalance = 0;
            }
            // call cleanBalance to clean up the balance value, so that small wobbles around the centre are ignored.
            copperStars[i].upDownBalance = cleanBalance(copperStars[i].upDownBalance);

            // balance of brightness/darkness
            if (copperStars[i].brightnessReading + copperStars[i].darknessReading > silentReading)
            {
                copperStars[i].brightDarkBalance = (copperStars[i].brightnessReading - copperStars[i].darknessReading) / (copperStars[i].brightnessReading + copperStars[i].darknessReading);
            }
            else
            {
                copperStars[i].brightDarkBalance = 0;
            }
            // call cleanBalance to clean up the balance value, so that small wobbles around the centre are ignored.
            copperStars[i].brightDarkBalance = cleanBalance(copperStars[i].brightDarkBalance);
        }
        // print out the readings for the first star every 50 loops, so that we can see what is happening with the readings.
        static int printCounter = 0;

        printCounter++;
        if (printCounter >= 50)
        {
            printCounter = 0;
            // print the LDR reading
            rt_printf("LDR reading: %.2f\n", gLDRReading);
            // print the smoothed LDR reading
            rt_printf("Smoothed LDR reading: %.2f\n", gLDRSmoothedReading);
            // print also what calibration measured LDR
            rt_printf("Calibration measured LDR: covered %.2f  open %.2f\n", LDRCoveredReading, gLDROpenReading);
            // print the light reading mapped from covered→open to 0→1
            rt_printf("Mapped LDR light reading: %.2f\n", gLDRLightReading);
            // peak holder for the piezo envelope
            rt_printf("Piezo peak: %.3f\n", gPiezoPeak);
            // set piezo peak back to 0
            gPiezoPeak = 0;

            // print the tap count
            rt_printf("Piezo tap count: %u\n", gTapCount);

            rt_printf("Ghost Frozen %d\n Held Light %.2f\n", gGhostFrozen, gHeldLight);

            // print every star that's currently being touched
            for (int s = 0; s < numStars; s++)
            {
                if (copperStars[s].starIsActive)
                {
                    rt_printf("Star %d cal: bright %.2f  down %.2f  dark %.2f  up %.2f | vol %.2f  upDown %.2f  brightDark %.2f\n",
                              s,
                              copperStars[s].brightnessReading,
                              copperStars[s].pitchBendDownReading,
                              copperStars[s].darknessReading,
                              copperStars[s].pitchBendUpReading,
                              copperStars[s].starVolume,
                              copperStars[s].upDownBalance,
                              copperStars[s].brightDarkBalance);
                }
            }
        }
        usleep(gTaskSleepTime);
    }
}

bool setup(BelaContext *context, void *userData)
{
    // Setup a Trill Craft sensor on i2c bus 1, using the default mode and address
    if (touchSensor.setup(1, Trill::CRAFT) != 0)
    {
        fprintf(stderr, "Unable to initialise Trill Craft\n");
        return false;
    }
    touchSensor.printDetails();

    // This line captures the untouched level of every pad, don't touch the stars while Ghost is starting
    touchSensor.updateBaseline();

    // Set and schedule auxiliary task for reading sensor data from the I2C bus
    Bela_runAuxiliaryTask(loop);

    // load the 14 audio files for the 7 copper stars, 7 attack and 7 loop and 7 textures, one using attackAudioFiles[i] and one using loopAudioFiles[i]
    for (int i = 0; i < numStars; i++)
    {
        gAttackSounds[i] = AudioFileUtilities::load(attackAudioFiles[i]);
        gLoopSounds[i] = AudioFileUtilities::load(loopAudioFiles[i]);
        gLoopTextures[i] = AudioFileUtilities::load(loopTextureFiles[i]);
        // check if the audio files were loaded successfully empty file check with .size() and say which file failed
        if (gAttackSounds[i].size() == 0)
        {
            fprintf(stderr, "Unable to load attack audio file for star %d\n", i);
            return false;
        }
        if (gLoopSounds[i].size() == 0)
        {
            fprintf(stderr, "Unable to load loop audio file for star %d\n", i);
            return false;
        }
        if (gLoopTextures[i].size() == 0)
        {
            fprintf(stderr, "Unable to load texture audio file for star %d\n", i);
            return false;
        }
    }
    // check how many channels each attack file has: 1 = mono, 2 = stereo
    for (int i = 0; i < numStars; i++)
        printf("Star %d attack channels: %u\n", i, (unsigned int)gAttackSounds[i].size());

    // Set up the filters for volume, up/down balance, and bright/dark balance resize lines
    gVolumeFilters.resize(numStars, Biquad::Settings({.fs = context->audioSampleRate, .type = Biquad::lowpass, .cutoff = filterCutoff, .q = 0.707, .peakGainDb = 0}));
    gUpDownBalanceFilters.resize(numStars, Biquad::Settings({.fs = context->audioSampleRate, .type = Biquad::lowpass, .cutoff = filterCutoff, .q = 0.707, .peakGainDb = 0}));
    gBrightDarkBalanceFilters.resize(numStars, Biquad::Settings({.fs = context->audioSampleRate, .type = Biquad::lowpass, .cutoff = filterCutoff, .q = 0.707, .peakGainDb = 0}));
    // setup the LDR smoothing filter
    gLDRFilter.setup(Biquad::Settings({.fs = context->audioSampleRate, .type = Biquad::lowpass, .cutoff = filterCutoff, .q = 0.707, .peakGainDb = 0}));
    // global biquad for the high pass filter remember stereo
    gHighPassFilterL.setup(Biquad::Settings({.fs = context->audioSampleRate, .type = Biquad::highpass, .cutoff = highPassCutoffL, .q = 0.707, .peakGainDb = 0}));
    gHighPassFilterR.setup(Biquad::Settings({.fs = context->audioSampleRate, .type = Biquad::highpass, .cutoff = highPassCutoffR, .q = 0.707, .peakGainDb = 0}));
    // release line to indicate that the setup was successful
    gReleaseCoeff = expf(-1.0f / (releaseTime * context->audioSampleRate));
    // audio to analouge ratio
    if (context->analogFrames)
        gAudioFramesPerAnalogFrame = context->audioFrames / context->analogFrames;
    // resize granBuffer to the constant × context->audioSampleRate
    gGranBuffer.resize(granBufferSeconds * context->audioSampleRate);
    // scope setup number traces and sample rate
    scope.setup(1, context->audioSampleRate);
    // work out coefficient for the grain envelope decay
    gPiezoEnvelopeCoefficient = expf(-1.0f / (piezoEnvelopeDecayTime * context->audioSampleRate));
    // setup the scatter coefficient
    gScatterCoefficient = expf(-1.0f / (scatterDecayTime * context->audioSampleRate));
    return true;
}

void render(BelaContext *context, void *userData)
{
    for (unsigned int n = 0; n < context->audioFrames; ++n)
    {
        // as two channels stereo
        float outL = 0;
        float outR = 0;
        // read the piezo
        float piezo = audioRead(context, n, 0);
        // rectify it
        float rectifiedPiezo = fabsf(piezo);
        // render the piezo envelope add an if loop for in case piezo envelope is bigger than piezo peak
        gPiezoEnvelope = gPiezoEnvelopeCoefficient * gPiezoEnvelope + (1.0f - gPiezoEnvelopeCoefficient) * rectifiedPiezo;
        if (gPiezoEnvelope > gPiezoPeak)
        {
            gPiezoPeak = gPiezoEnvelope;
        }
        // bool that is true when when the gPiezoEnvelope is bigger than the threshold
        bool piezoAboveThreshold = gPiezoEnvelope > piezoTapThreshold;
        // if its above now and it was not before add 1 to the tap count
        if (piezoAboveThreshold && !gPiezoWasAboveThreshold)
        {
            gTapCount++;
            // flip the freeze on each tap
            gGhostFrozen = !gGhostFrozen;
            // if that tap just unfroze ghost it was a release so trigger scatter
            if (!gGhostFrozen)
            {
                gScatterAmount = 1.0f;
            }
        }
        // store above now into piezo above threshold
        gPiezoWasAboveThreshold = piezoAboveThreshold;
        // line that decays the scatter amount every sample
        gScatterAmount *= gScatterCoefficient;

        // read the LDR sensor value from A0, only on frames that have a new analogue sample
        if (gAudioFramesPerAnalogFrame && !(n % gAudioFramesPerAnalogFrame))
        {
            gLDRReading = analogRead(context, n / gAudioFramesPerAnalogFrame, 0);
            // LDR calibration, update the open reading and increment the update count.
            if (gLDRUpdateCount < context->analogSampleRate)
            {
                if (gLDRReading > gLDROpenReading)
                {
                    gLDROpenReading = gLDRReading;
                }
                gLDRUpdateCount++;
            }
            // Once the counter has passed one second: map the reading from covered→open to 0→1, then constrain it between 0 and 1.
            else
            {
                // safety check: if the room was too dark at startup, there's no usable range, so keep light at 0
                if (gLDROpenReading - LDRCoveredReading < 0.05f)
                {
                    gLDRLightReading = 0.0f;
                }
                // otherwise map covered→open to 0→1 and keep it between 0 and 1
                else
                {
                    gLDRLightReading = (gLDRReading - LDRCoveredReading) / (gLDROpenReading - LDRCoveredReading);
                    gLDRLightReading = fmaxf(0.0f, fminf(gLDRLightReading, 1.0f));
                }
            }
        }

        // smooth every sample, light through new biquad filter, store smoothed result. Biquad filter initialized in setup.
        gLDRSmoothedReading = gLDRFilter.process(gLDRLightReading);

        // hold the light value if the ghost is frozen If not frozen, copy gLDRSmoothedReading into the held light.If frozen, do nothing, so it keeps the last value. This is the heldOutward pattern again.
        if (!gGhostFrozen)
        {
            gHeldLight = gLDRSmoothedReading;
        }

        // Apply the smoothing filter to the readings for volume, up/down balance, and bright/dark balance keeping raw smoothed values separate
        for (int i = 0; i < numStars; i++)
        {
            copperStars[i].smoothedStarVolume = gVolumeFilters[i].process(copperStars[i].starVolume);
            copperStars[i].smoothedUpDownBalance = gUpDownBalanceFilters[i].process(copperStars[i].upDownBalance);
            copperStars[i].smoothedBrightDarkBalance = gBrightDarkBalanceFilters[i].process(copperStars[i].brightDarkBalance);
        }
        // play each star's sound
        for (int i = 0; i < numStars; i++)
        {
            // 1. just touched? restart from the beginning of the attack
            if (copperStars[i].starIsActive && !copperStars[i].wasActive)
            {
                copperStars[i].playhead = 0;
                copperStars[i].inLoop = false;
            }
            copperStars[i].wasActive = copperStars[i].starIsActive;

            // working out the outwards to see how far finger is from the centre, 0 in the centre 1 in the edge, same theory as the balances. ignore the sign and take whichevers bigger
            float outward = fmaxf(fabsf(copperStars[i].smoothedUpDownBalance), fabsf(copperStars[i].smoothedBrightDarkBalance));
            // cap outwards at 1
            outward = fminf(outward, 1.0f); // cap outwards at 1

            // while star is active store current outward in heldOutward, when released dont update so that it keeps the last value of outward for the fade out, so that the fade out is at the same balance as when it was released
            if (copperStars[i].starIsActive)
            {
                copperStars[i].heldOutward = outward;
                // stores the star’s current smoothed up/down balance in heldUpDownBalance
                copperStars[i].heldUpDownBalance = copperStars[i].smoothedUpDownBalance;
                // stores the star’s current smoothed bright/dark balance in heldBrightDarkBalance
                copperStars[i].heldBrightDarkBalance = copperStars[i].smoothedBrightDarkBalance;
            }
            // pitch bend line one how many semitones to bend, which is up to 1 semitone
            float bendSemitones = copperStars[i].heldUpDownBalance * maxPitchBendSemitones;
            // pitch bend line 2 turn semitones back to playback speed
            float playbackSpeed = powf(2.0f, bendSemitones / 12.0f);

            // the entire texture file and sound file (all channels), not just channel 0
            std::vector<std::vector<float>> &textureFile = gLoopTextures[i];
            std::vector<std::vector<float>> &soundFile = copperStars[i].inLoop ? gLoopSounds[i] : gAttackSounds[i];
            // right channel
            unsigned int textureRight = (textureFile.size() > 1) ? 1 : 0; // choose right channel if available
            unsigned int soundRight = (soundFile.size() > 1) ? 1 : 0; // choose right channel if available

            // 3. while touched, follow the press; after release, fade out slowly
            if (copperStars[i].starIsActive)
                copperStars[i].envelope = copperStars[i].smoothedStarVolume;
            else
                copperStars[i].envelope *= gReleaseCoeff; // Adjust the fade-out rate as needed

            // the two volume knobs controlled by outward
            float harmonicGain = cosf(copperStars[i].heldOutward * M_PI_2); // 0 at edge, 1 at centre
            float textureGain = sinf(copperStars[i].heldOutward * M_PI_2);  // 1 at edge

            // the mix as two lines take the blended sample then apply envelope and headroom 0 at centre 1 at edge now with readInterpolated
            float blendedSampleL = readInterpolated(soundFile[0], copperStars[i].playhead) * harmonicGain + readInterpolated(textureFile[0], copperStars[i].texturePlayhead) * textureGain;
            float blendedSampleR = readInterpolated(soundFile[soundRight], copperStars[i].playhead) * harmonicGain + readInterpolated(textureFile[textureRight], copperStars[i].texturePlayhead) * textureGain;
            
            // make sure stereo
            outL += blendedSampleL * copperStars[i].envelope / mixHeadroom;
            outR += blendedSampleR * copperStars[i].envelope / mixHeadroom;

            // move the playhead forward by playbackSpeed and loop back to the start if it reaches the end of the sound file 1.
            copperStars[i].playhead += playbackSpeed;
            if (copperStars[i].playhead >= soundFile[0].size())
            {
                copperStars[i].inLoop = true;
                copperStars[i].playhead -= soundFile[0].size(); // loop back to the start
            }
            // move the texture playhead forward by playbackSpeed and loop back to the start if it reaches the end of the texture file
            copperStars[i].texturePlayhead += playbackSpeed;
            if (copperStars[i].texturePlayhead >= textureFile[0].size())
            {
                copperStars[i].texturePlayhead -= textureFile[0].size();
            }
        }
        // if ghost is frozen stop recording
        if (!gGhostFrozen)
        {
            // write and increment the granulator buffer
            if (gWritePointer >= gGranBuffer.size())
                gWritePointer = 0; // loop back to the start of the granulator buffer
            // visualize the granulator buffer on the scope
            scope.log(gGranBuffer[gWritePointer]);
            gGranBuffer[gWritePointer] = (outL + outR) * 0.5f; // store the average of left and right channels
            gWritePointer++;
        }
        // GRAIN: work out which slot to read (start + how far through), wrapped round the buffer
        unsigned int readPosition = (gGrainStartPosition + gGrainCounter) % gGranBuffer.size();
        // read it: this is the grain's sound for this sample
        float grainSample = gGranBuffer[readPosition];
        // half sin wave sin(π × x), where x goes from 0 to 1 across the grain
        // how far through the grain 0-1 counter/length
        float grainPhase = (float)gGrainCounter / (float)gGrainLength;
        // the window value sinf(M_PI * grainPhase)
        float window = sinf(M_PI * grainPhase);
        // apply the window to the grain sample
        grainSample *= window;

        // move one sample further through the grain
        gGrainCounter++;

        // end of the grain? choose where the next one starts
        if (gGrainCounter >= gGrainLength)
        {
            // normal length from the held light (no 'float' at the start, so it updates the global)
            gGrainLength = (unsigned int)map(gHeldLight, 1.0f, 0.0f, minGrainSeconds * context->audioSampleRate, maxGrainSeconds * context->audioSampleRate);
            // shortest scatter grain in samples, then a random length between that and twice that (randomness avoids a buzz)
            unsigned int minScatterSamples = (unsigned int)(minScatterGrainSeconds * context->audioSampleRate);
            unsigned int scatterLength = rand() % minScatterSamples + minScatterSamples;
            // crossfade normal and scatter length using the scatter amount
            gGrainLength = (unsigned int)((1 - gScatterAmount) * gGrainLength + gScatterAmount * scatterLength);
            // random distance back, using the final length
            unsigned int randomBack = rand() % (unsigned int)(2 * context->audioSampleRate) + gGrainLength;
            gGrainStartPosition = (gWritePointer - randomBack + gGranBuffer.size()) % gGranBuffer.size();
            gGrainCounter = 0;
        }

        // final output: mix the grain with the original output make stereo
        float finalOutputL;
        float finalOutputR;
        if (gGhostFrozen)
        {
            // all of out and grainSample x held light x frozen grain gain, make sure stereo
            finalOutputL = outL + grainSample * gHeldLight * frozenGrainGain;
            finalOutputR = outR + grainSample * gHeldLight * frozenGrainGain;
        }
        else
        {
            // multiply it by 0 when the scatter amount is 1 (burst at full, normal grains silent);1 when the scatter amount is 0 (no burst, normal grains as usual).
            finalOutputL = outL * (1 - gHeldLight) + grainSample * gHeldLight * (1 - gScatterAmount);
            finalOutputR = outR * (1 - gHeldLight) + grainSample * gHeldLight * (1 - gScatterAmount);
        }
        // scatter burst on top, which fades to nothing as gScatterAmount decays
        finalOutputL += grainSample * gScatterAmount * scatterGain;
        finalOutputR += grainSample * gScatterAmount * scatterGain;

        // apply the high pass filter to the final output
        finalOutputL = gHighPassFilterL.process(finalOutputL);
        finalOutputR = gHighPassFilterR.process(finalOutputR);

        // send finalOutput to the audio output
        for (unsigned int c = 0; c < context->audioOutChannels; ++c)
            audioWrite(context, n, c, c == 0 ? finalOutputL : finalOutputR);
    } // closes the n loop
} // closes render

void cleanup(BelaContext *context, void *userData)
{
}
